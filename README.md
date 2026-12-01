# Xiaomi Redmi Note 12 4G (tapas/topaz) (`topaz`)

| | |
| --- | --- |
| Device | Xiaomi Redmi Note 12 4G (`tapas` / `topaz`, verified on `tapas_global` `23021RAAEG`, 6 GB RAM) |
| SoC | Qualcomm Snapdragon 685 / SM6225 (`khaje`, `sm6225`); `soc.dtsi` |
| State | Phase 1 scaffolded & hardware verified from live FDT/dmesg; Phase 0 kernel build in progress (`xnu-12377.121.6`) |

Nothing in the procedure writes to the phone's storage. It is started with `fastboot boot` and runs
from RAM; a reboot brings Android back. It needs an unlocked bootloader.

## State

Say what was seen on the phone and what was not. "Compiles", "passes the host tests" and "seen working
on the phone" are three different statements: give the date and the Darwin build for the last one.

| What | Feature / boot argument | State |
| --- | --- | --- |
| Boot to the home screen | — | |
| Touch | | |
| Buttons | `buttons-pmic` / `buttons=1` | |
| CPU frequency | `cpufreq-epss` / `cpufreq=1` | |
| Brightness | `backlight { }` / `backlight=` | |
| Temperature | `thermal { }` / `thermal=` | |
| GPU | `gpu-a660` / `gpu=1` | |
| Sound, camera, Wi-Fi, haptics | | |

`tools/boards.py status topaz` on the main branch lists every feature with what it still needs.

## Where the values come from

For each section of `board.dts`: the node of the Android device tree, the file of the vendor's kernel
or of Linux, or what was measured on the phone. The device tree itself is never committed.

## What a boot needs besides this package

The UEFI port for the phone, the firmware files taken from the same phone, and anything that is not
published. Say plainly whether somebody else can reproduce the boot from this package and the main
branch alone.

## Notes

What the next person should know: what was tried and did not work, what is left alone on purpose.
