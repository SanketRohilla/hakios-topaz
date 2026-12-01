# Redmi Note 12 4G (`tapas` / `topaz`, SM6225) Hardware Notes

Verified directly from live device (`2b0b8b93`, `product:tapas_global`, `model:23021RAAEG`, 6 GB RAM) via `/sys/firmware/fdt`, `dmesg`, and `sysfs`.

## Critical Backups
Saved outside git at `~/stock_backup/topaz_critical/` with verified SHA-256 checksums:
- `persist.img` (32 MiB)
- `modemst1.img` (3 MiB)
- `modemst2.img` (3 MiB)

Vendor firmware blobs pulled to `~/hakios-topaz-dev/vendor-firmware/` (`55` files from `/vendor/firmware`, `657` files from `/vendor/firmware_mnt/image`).

## Verified Hardware Subsystems

| Subsystem | Verified Hardware | Key Addresses / Pins / Notes |
| --- | --- | --- |
| **SoC** | Qualcomm SM6225 (`khaje`, `soc_id=518`, rev `1.0`) | Peripheral window `0x00400000` (`0x3fc00000`) |
| **CPUs** | 4x Silver (`cpu@0..3`, `MPIDR 0x000..0x003`, no TGran16) + 4x Gold (`cpu@100..103`, `MPIDR 0x100..0x103`, 16K pages OK), ARMv8.0-A (no LSE) | **Needs Silver→Gold PSCI handoff (`0x100`) and ARMv8.0 kernel flags** (`XNU_CPU_FLAGS=""` or `-march=armv8-a -mtune=cortex-a73`) |
| **Memory** | 6 GB RAM (`ddr_size = 0x6`) | `0x40000000..0x7cc00000`, `0x80000000..0x100000000`, `0x100000000..0x1c0000000` |
| **Display Panel** | `qcom,mdss_dsi_panel_m7_38_0c_0a_fhdp_video` | 1080×2400 OLED, `dsi_video_mode`, 120/90/60 Hz (`dfps = 0x78 0x5a 0x3c`), DCS backlight (`min=1, max=2047, init=307, 2B MSB-first`), DSC 1.1 |
| **Display Clocks** | `gcc` `0x01400000`, `dispcc` `0x05f00000` | `gcc_disp_ahb_clk` `0x1700c`, `mdss_core_gdsc` `0x1004` (`0x5f01004`), `disp_cc_mdss_ahb_clk` `0x104c` |
| **Touchscreen** | FocalTech **FT5452** (`IC ID: 0x5452`, FW `0x36`, own flash) | QUP0 SE2 (`i2c1` @ `0x4a88000`, addr `0x38`): SDA GPIO `6`, SCL GPIO `7` (WEST); IRQ GPIO `80`, RESET GPIO `86` (WEST); AVDD GPIO `36` (**EAST** tile `0xd00000`) |
| **TLMM (GPIO)** | Tiled `qcom,khaje-pinctrl` @ `0x00400000` | WEST `0x00500000` (GPIO 4/5/6/7/80/86/92), SOUTH `0x00900000`, EAST `0x00d00000` (GPIO 36) |
| **GPU** | Qualcomm Adreno 610 (`Adreno610v2`, `chipid = 0x06010001`) | Base `0x05900000`, GPUCC `0x05990000`, IRQ SPI `0xb1`, `pil_gpu_mem` `0x55b15000` (`0x2000`), **NO GMU** (uses `a630_sqe.fw` + `a610_zap`) |
| **Storage** | UFS (`ufshc@4804000`) | `0x04804000` |
| **Keys / PMIC** | `qcom,pm6125@0` via SPMI (`0x01c40000`) | `pon` `0x008` (`qpnp-power-on@800`), `volume-up` `0x0c4` (PM6125 GPIO5) |
| **Audio / Amp** | WCD937x codec (reset GPIO `92`), `aw87xxx_pa` @ `0x59` | `spkr_1_sd_n` GPIO `106`, `adsp` firmware in `/vendor/firmware_mnt/image/adsp.*` |
| **Wi-Fi / BT** | `bt_wcn3990` + Q6V5 modem/WLAN (`modem_a`) | `bt-sw-ctrl-gpio` GPIO `87`; SM6225 uses **RPM** (`rpm_msg_ram` `0x045f0000`), not RPMh |
| **ABL Quirks** | Xiaomi SM6225 ABL | Requires **Android boot header v4** (ignores v1/v2) |
