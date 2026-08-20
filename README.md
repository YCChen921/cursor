# cursor

## STM32U5A5 IAP + Secure Boot

現有 CubeMX / CubeIDE IAP（Bootloader + App）要在 **STM32U5A5VJT6** 上加入 Secure Boot 時，請看：

- [docs/STM32U5A5-Secure-Boot-IAP.md](docs/STM32U5A5-Secure-Boot-IAP.md)

重點：

- STM32U5 **不能**靠 CubeMX Boot Path / 勾 TrustZone 就得到 Secure Boot
- 官方方案是 **STM32CubeU5 SBSFU（MCUboot）**，不是 X-CUBE-SBSFU
- 現有 IAP Bootloader 應改成 Loader／下載到 slot；驗證與跳轉交給 `SBSFU_Boot`
