# STM32U5A5VJT6：在現有 CubeMX / CubeIDE IAP 專案加入 Secure Boot

本文說明如何把「傳統 IAP（Bootloader + App）」升級成 STM32U5 官方支援的 **Secure Boot + Secure Firmware Update（SBSFU）**。

適用條件：

- MCU：`STM32U5A5VJT6`（4 MB Flash、TrustZone-M、PKA / AES / HASH / SAES）
- 開發：STM32CubeMX + STM32CubeIDE
- 現況：已有 IAP Bootloader 與 Application，開機後由 Bootloader 決定是否更新、再跳到 App

---

## 1. 先講結論

**不能只在現有 IAP Bootloader 加 CRC / 簽名檢查，就稱為 Secure Boot。**  
STM32U5 出廠也**沒有**預裝 Secure Boot。真正的 Secure Boot 必須滿足：

1. Reset 後**唯一入口**一定是不可竄改的 Root of Trust（RoT）
2. RoT 用非對稱金鑰驗證韌體**真實性**（ECDSA）與**完整性**（SHA-256）
3. 驗證通過後才跳 App；金鑰與驗證程式在跳轉前被 **HDP 藏起來**
4. RoT 本身被 **WRP 寫保護**（必要時再加 **BOOT_LOCK**、**RDP**）

對 STM32U5，ST 官方方案是：

| 方案 | 位置 | 何時用 |
|------|------|--------|
| **STM32CubeU5 SBSFU**（MCUboot） | `Projects/B-U585I-IOT02A/Applications/SBSFU` | **現有 IAP 要加 Secure Boot：選這個** |
| STM32CubeU5 TFM | 同套件 `Applications/TFM` | 還需要 PSA 安全服務（安全儲存、加密 API） |
| X-CUBE-SBSFU | 舊系列套件 | **不要用**，不支援 Cortex-M33 / U5 |
| CubeMX Boot Path / OEMiRoT | STM32H5 / U3 等較新系列 | **U5 沒有這個精靈**，不能靠 CubeMX 一鍵產生 RoT |

CubeMX 在 U5 上能做的是：**產生 TrustZone App（Secure + NonSecure）**。  
**SBSFU_Boot（真正的 Secure Boot）必須從 CubeU5 範例移植，不能靠 `.ioc` 產生。**

---

## 2. 現有 IAP 與 SBSFU 差在哪

```mermaid
flowchart LR
  subgraph today [現有 IAP]
    R1[Reset] --> BL[IAP Bootloader]
    BL -->|原樣寫入 Flash| APP[Application]
    BL -->|無密碼學或僅 CRC| APP
  end

  subgraph sbsfu [加入 Secure Boot 後]
    R2[Reset] --> SB[SBSFU_Boot MCUboot]
    SB -->|ECDSA + SHA256 驗證| SA[Secure App 可很小]
    SA --> NSA[NonSecure App 現有應用]
    LD[Loader / IAP 下載端] -->|寫入 MCUboot image| SLOT[Download / Primary slot]
    SLOT --> SB
  end
```

| 項目 | 現有 IAP | SBSFU Secure Boot |
|------|----------|-------------------|
| 開機入口 | 通常 `0x08000000`，TZEN=0 | `SECBOOTADD0` → Secure Flash（例如 `0x0C006000`） |
| Bootloader 角色 | 下載 + 寫 Flash + 跳 App | **只驗證 / 安裝 / 跳轉**；下載改由 Loader 或 App 做 |
| 更新檔格式 | 多半是 raw `.bin` / 自訂封包 | **MCUboot image**（header + 韌體 + TLV + ECDSA 簽名，可再加密） |
| 寫入位置 | App 固定區 | Primary slot（執行）+ 可選 Secondary slot（下載） |
| 保護 | 通常沒有 WRP / HDP / RDP | WRP + HDP + TrustZone +（量產）RDP / BOOT_LOCK |
| TrustZone | 通常關閉 | **必須開啟 TZEN=1**，否則沒有 HDP 時間隔離 |

現有 IAP Bootloader **不應再當 Reset 後第一段程式**。它應變成：

- **SBSFU_Loader**（reset 時按鍵進入的本機下載器），或
- App 裡的「下載到 secondary slot」功能

驗證與安裝一律交給 `SBSFU_Boot`。

---

## 3. 建議架構（對應現有兩個專案）

```
Flash (STM32U5A5, Dual Bank, 4 MB, page = 8 KB)
┌─────────────────────────────────────────────┐
│ HASH 參考 / NV counter / 金鑰區 (Secure)    │  WRP + HDP
│ SBSFU_Boot 程式 (MCUboot, ~72 KB)           │  不可更新
│ SBSFU_Boot 跳轉 stub (非 HDP)               │
├─────────────────────────────────────────────┤
│ Primary slot：Secure App (預設 24 KB)       │  可更新、需簽名
│ Primary slot：NonSecure App（現有 App）     │  可更新、需簽名
├─────────────────────────────────────────────┤
│ Secondary slot（建議打開，對應 IAP 下載區） │  候選韌體
├─────────────────────────────────────────────┤
│ Loader（可選；現有 IAP 通訊協定可放這裡）   │  WRP，不可更新
└─────────────────────────────────────────────┘
```

官方 `flash_layout.h` **已支援 `STM32U5A5xx`**：

- 單 Bank 大小 `FLASH_B_SIZE = 0x200000`（2 MB），總計 4 MB
- Dual slot 時 NS App 約 **1184 KB**
- `MCUBOOT_PRIMARY_ONLY` 時 NS App 約 **3.08 MB**（下載時直接覆寫執行槽，安全性較差、空間較大）

**對現有 IAP 建議：關掉 `MCUBOOT_PRIMARY_ONLY`，保留 secondary slot。**  
這樣 App 執行時可下載新檔到下載槽，reset 後由 Boot 驗證再安裝，行為最接近原本 IAP。

---

## 4. 實作路徑（不要從現有 `.ioc` 硬改）

正確順序是 **先讓官方 SBSFU 在你的料號上跑通，再搬你的 App / IAP**。

### 階段 0：環境

- STM32CubeU5（建議最新版，至少含 SBSFU 範例）
- STM32CubeIDE + CubeMX
- STM32CubeProgrammer **≥ 2.14**
- Python 3 + `imgtool`（範例的 `AppliCfg.py` / 簽名腳本會用到）
  - 見套件內 `Utilities/PC_Software/ROT_AppliConfig/README.md`
- PC 終端機需支援 Ymodem（官方 Loader 預設用這個；你可改成現有 IAP 協定）

### 階段 1：把 SBSFU 改成 U5A5（CubeIDE）

複製：

```
STM32Cube_FW_U5_Vx.x.x/Projects/B-U585I-IOT02A/Applications/SBSFU
```

對 **SBSFU_Boot、SBSFU_Appli_Secure、SBSFU_Appli_NonSecure、SBSFU_Loader_Secure、SBSFU_Loader_NonSecure** 每一個專案：

1. **Properties → C/C++ General → Paths and Symbols → Symbols → GNU C**  
   `STM32U585xx` 改成 **`STM32U5A5xx`**
2. **Properties → C/C++ Build → Settings → Build Steps → Pre-build**  
   預處理巨集同樣改成 `-DSTM32U5A5xx`
3. 確認 linker / scatter 由 `flash_layout.h` 預編譯產生（範例已有 prebuild），不要用手改位址卻漏改 layout

CubeIDE 限制：SBSFU **只支援 Release**（Flash mapping 約束）。Release 仍可用 `-g3` 除錯。

板級差異（自訂板必改）：

| 檔案 / 設定 | 要改什麼 |
|-------------|----------|
| UART（log / Ymodem） | 換成你的 IAP 通訊口 |
| User button | Loader 進入條件（官方是 reset 時按鍵） |
| Tamper | **預設全開**。自訂板沒接 TAMP 腳會一直 reset。開發期改 `boot_hal_cfg.h`：`TFM_TAMPER_ENABLE` = `NO_TAMPER` 或 `INTERNAL_TAMPER_ONLY` |
| LED / GPIO | 官方用 PH6/PH7，U5A5VJT6 LQFP100 不一定有 |

先用官方 dummy App 跑通：**Boot 驗證 → 跳 App → Loader 下載簽名檔 → 再驗證安裝**。  
這一步沒過，不要搬現有應用。

### 階段 2：Option Bytes（TrustZone + 開機入口）

開發期用範例的 `regression.sh` / `SBSFU_UPDATE.sh`。手動時重點如下（數值以官方 U585 範例為準，移植後以你產生的 mapping 為準）：

| Option byte | 開發期建議 | 意義 |
|-------------|------------|------|
| `TZEN` | 1 | 開啟 TrustZone；Secure Boot 必要 |
| `DBANK` | 1 | Dual bank |
| `SWAP_BANK` | 0 | 不要與 Boot 預期不一致 |
| `RDP` | 0xAA（Level 0） | 開發期；量產再升 Level 1 |
| `SECBOOTADD0` | 對應 SBSFU_Boot 入口 | 例如範例 `0x1800C0` → `0x0C006000` |
| `NSBOOTADD0` | `0x100000` → `0x08000000` | NS 開機向量（系統仍先走 Secure） |
| `BOOT_LOCK` | 開發 0 / 量產 1 | 鎖死只能從 RoT 開機 |
| `SRAM2_RST` | 0 | reset 清 SRAM2（金鑰殘留） |

`TZEN=1` 後，CPU 一定從 **Secure** 啟動。舊的「整個專案當 NonSecure、從 `0x08000000` 跑 IAP」會直接失敗。

關閉 TZEN 必須走 **RDP regression**（見 AN5347），不能只把 option byte 勾掉。

### 階段 3：用 CubeMX 重建「App」，不要重建 Boot

現有 App 的 `.ioc` 建議：

1. 開一個**新的** CubeMX 專案，MCU 選 `STM32U5A5VJT6`
2. 啟用 **TrustZone**
   - Secure 專案：只留極少程式（跳 NS、必要時 GTZC / SAU / 安全 GPIO）
   - NonSecure 專案：搬現有 App 原始碼
3. **不要**在 CubeMX 裡做 IAP Bootloader 當第一開機映像
4. 產生程式碼後：
   - **丟掉 CubeMX 產生的 linker script**
   - 改用 SBSFU 的 `stm32u5xxx_flash_s.ld` / `_ns.ld`（由 `flash_layout.h` 產生）
   - Secure `main` 必須把 NS VTOR 指到 SBSFU 定義的 `NS_CODE_START`（見 `region_defs.h`）
   - 接上範例的 **prebuild / postbuild**（組 S+NS、呼叫 imgtool 簽名／加密）

ST 社群常見成功做法：先只替換 `SBSFU_Appli` 的 **NonSecure** 原始碼，Secure 與 Boot 先不動。  
失敗案例多半是：CubeMX linker 與 slot 位址不一致，Boot log 停在 `Jumping to the first image slot`。

### 階段 4：把現有 IAP「下載功能」接進來

現有 Bootloader 的通訊協定（UART / USB DFU / 自訂）可以保留，但寫 Flash 規則必須改：

**不可再做：**

- 把 raw `.bin` 寫到舊 App 起始位址
- 擦除 Boot / 金鑰 / WRP 區
- 寫完直接跳 App（跳過 MCUboot 驗證）

**改成：**

1. Host 端用 **imgtool** 產出：
   - 工廠初次燒錄：`*_init.bin`（明文簽名，給 `SBSFU_UPDATE`）
   - 現場更新：`*_enc_sign.bin` 或 `*_sign.bin`
2. Loader / App 把整包 image 寫入 **secondary slot**（或 PRIMARY_ONLY 時寫 primary）
3. 寫入 magic / 觸發安裝後 **reset**
4. `SBSFU_Boot` 負責驗證、解密、anti-rollback、安裝、再跳 App

對應 `flash_layout.h`：

```c
/* 建議：雙槽，行為最接近現有 IAP */
#undef  MCUBOOT_PRIMARY_ONLY

/* overwrite：下載槽覆蓋執行槽（簡單，類似傳統 IAP） */
#define MCUBOOT_OVERWRITE_ONLY

/* 若要試驗性開機、失敗自動換回，拿掉上一行改用 swap，App 還需「確認映像」 */

#define MCUBOOT_EXT_LOADER   /* 保留本機 Loader；可把舊 IAP UI/協定放這裡 */
#define MCUBOOT_APP_IMAGE_NUMBER 1  /* S+NS 一個簽名；先求穩 */
```

若更新走 USB DFU：**工廠第一次佈署 SBSFU 必須用 SWD/ST-LINK**。系統 ROM DFU 無法可靠寫 Secure 區（`0x0Cxxxxxx`）。現場更新應走 SBSFU Loader/App，不要用系統 DFU 直接燒 slot。

### 階段 5：金鑰與量產

1. **不要用範例 `keys.c`。** 執行：

   ```
   SBSFU_Boot/STM32CubeIDE/keygen.sh
   ```

2. 私鑰只放在簽章伺服器 / HSM，不要進 Git。
3. 預設密碼學（`mcuboot_config.h`）：
   - 簽名：ECDSA P-256
   - 加密：AES-CTR-128，金鑰用 ECIES-P256 包在 image 裡
   - U5 可用 PKA / AES / HASH 硬體加速（`BL2_HW_ACCEL_ENABLE`）
4. 量產再依序開啟（開發期先別一次全開）：
   - WRP 鎖 Boot + Loader
   - HDP 藏金鑰（Boot 跳 App 前啟用）
   - `BOOT_LOCK`
   - RDP Level 1（再升 Level 2 前必須確認有 regression 密碼 / DA 策略）

---

## 5. CubeMX / CubeIDE 檢查清單

### CubeMX（僅 App）

- [ ] MCU：STM32U5A5VJT6
- [ ] Enable TrustZone
- [ ] Secure 專案極小；業務放 NonSecure
- [ ] 不要把 IAP Bootloader 設成 `0x08000000` 唯一映像
- [ ] GTZC / SAU / MPCBB 與 SBSFU `region_defs.h` 一致（否則 NS 一跑就 HardFault）
- [ ] 產生後改 linker + 接 SBSFU postbuild

### CubeIDE 編譯順序（強制）

1. `SBSFU_Boot` → `SBSFU_Boot.bin`（含 provision 金鑰）
2. `SBSFU_Appli` Secure
3. `SBSFU_Appli` NonSecure → `sbsfu_app.bin` / `sbsfu_app_init.bin` / `sbsfu_app_enc_sign.bin`
4. （可選）`SBSFU_Loader` Secure + NonSecure → `loader.bin`
5. `regression.sh` 初始化 option bytes  
6. `SBSFU_UPDATE.sh` 燒 Boot + init image + Loader  
7. Reset（開發中若進入 tamper lock，先關掉外部 tamper 或拔除會拉 reset 的除錯線）

### App 連結器必對齊的巨集

來自 SBSFU `Linker/region_defs.h`（由 `flash_layout.h` 算出，不要手填魔術數字）：

- `S_CODE_START` / `S_CODE_SIZE`
- `NS_CODE_START` / `NS_CODE_SIZE`
- `S_DATA_START` / `NS_DATA_START`（SRAM 安全切割）

VTOR：

- Secure：Boot 跳到 Secure App Reset_Handler
- Secure App 再 `TZ` 跳到 `NS_CODE_START`

---

## 6. 現有兩個專案怎麼「對應過去」

| 現有專案 | 新位置 | 改動重點 |
|----------|--------|----------|
| IAP Bootloader | `SBSFU_Loader`（NS 為主，S 只留 flash 寫入安全服務）或 App 內 download | 寫 **slot + MCUboot image**，不跳 App |
| Application | `SBSFU_Appli_NonSecure` | 起始位址改 slot；向量表；若用 swap 需呼叫 confirm |
| （無） | `SBSFU_Boot` | 全新，來自官方範例 |
| （無） | `SBSFU_Appli_Secure` | 可幾乎空；只需正確跳 NS |

App 若目前假設「自己從 `0x0800xxxx` 開始、Bootloader 在前面」：

- 必須改 scatter/ld、中斷向量、所有絕對位址（含 EEPROM 模擬、參數區）
- 參數區不要放進 HDP/WRP，也不要放進 image header 會被覆蓋的 slot 尾端

---

## 7. 常見踩坑

1. **以為 CubeMX 勾 TrustZone = Secure Boot**  
   TrustZone 只是隔離；沒有 MCUboot 驗證就不算 Secure Boot。

2. **Tamper 預設開啟**  
   自訂板沒短接官方 tamper 腳會一直卡 reset。開發先關外部 tamper。

3. **除錯器掛在 reset 線**  
   可能被當成入侵。先確認無除錯器也能開機。

4. **CubeMX linker 沒換成 SBSFU layout**  
   Boot 顯示 jumping 後沒反應。

5. **現場仍傳 raw bin**  
   驗證必失敗。產線 / OTA 工具鏈要改簽章。

6. **開發用完 TZEN=1，想跑回舊 IAP**  
   必須依 AN5347 做 RDP + TZEN regression，否則舊專案無法執行。

7. **USB DFU 工廠燒 Secure 區**  
   第一次佈署用 ST-LINK。

8. **金鑰進版控**  
   範例金鑰等於沒有 Secure Boot。

---

## 8. 官方文件（請對照最新版）

| 文件 | 用途 |
|------|------|
| [AN5447](https://www.st.com/resource/en/application_note/an5447-overview-of-secure-boot-and-secure-firmware-update-solution-on-arm-trustzone-stm32-microcontrollers-stmicroelectronics.pdf) | U5 SBSFU / TF-M Secure Boot 總覽 |
| [UM2851](https://www.st.com/resource/en/user_manual/um2851-getting-started-with-stm32cubeu5-tfm-application-stmicroelectronics.pdf) | Flash 配置、保護、開機流程（SBSFU 與 TFM 共用概念） |
| [AN5347](https://www.st.com/resource/en/application_note/an5347-introduction-to-arm-trustzone-features-on-stm32l5-stm32u5-and-stm32u3-mcus-stmicroelectronics.pdf) | TZEN 開關、RDP regression |
| [AN5421](https://www.st.com/resource/en/application_note/an5421-getting-started-with-stm32-mcus-and-armtrustzone-development-stmicroelectronics.pdf) | CubeIDE TrustZone 雙專案 |
| [SBSFU by MCUboot wiki](https://wiki.st.com/stm32mcu/wiki/Security:SBSFU_by_MCUboot) | U5 用 SBSFU 名稱，等同其他系列的 OEMiRoT |
| CubeU5 `Applications/SBSFU/README` | 編譯順序、option bytes、U5A5 改 symbol 步驟 |

---

## 9. 最小可行目標（MVP）

若目標只是「App 開機前必須通過簽名驗證，IAP 仍能更新」：

1. 以 CubeU5 SBSFU 為基底，device 改 `STM32U5A5xx`
2. 關掉 primary-only，保留 secondary slot + overwrite
3. 現有 App 進 NonSecure slot，Secure App 維持官方最小實作
4. 現有 IAP 協定只改「寫入 secondary slot 的 MCUboot image」
5. 自產 ECDSA 金鑰；開發期 RDP0；量產再 WRP/HDP/RDP1

這條路比在舊 Bootloader 自幹 PKA 簽名驗證短，也才用得到 U5 的 HDP / TrustZone 時間隔離。
