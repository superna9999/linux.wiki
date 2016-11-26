# Oxford Semiconductor OXNAS Platform

OX820/PLX820 Based devices are needed for upstreaming/testing, please contact narmstrong(at)baylibre.com
If somehow it's possible to get Documentation on registers, I'll be happy to sign any NDA in order to improve upstream support.

## Phase 1

Targets only the OX810SE SoC.

Upstream target:
 * pinctrl : Merged for 4.8, merged in linux 4.8-rc1 tree
 * clock : Present since 4.7
 * clocksource : Merged for 4.8, merged in linux 4.8-rc1 tree
 * arm-soc : Present since 4.7
 * arm-soc-dt : Present since 4.7
 * reset : Present since 4.7

Phase 1 is complete as for 4.8.

## Phase 2

 * Initial 0X820 support
  * clocksource : Merged for 4.9
  * pinctrl : Merged for 4.10 
  * clk : Merged for 4.10
  * reset : Merged for 4.10
  * smp : GIT pull Merged for 4.10
  * dts : GIT pull Merged for 4.10, clean dt-bindings include postponed for 4.11
  * nand : Merged for 4.10
  * ethernet : Merged for 4.10

Phase 2 is expected to be complete for 4.10.

## Scheduled
 * usb
 * sata (single port)

# Amlogic GX (GXBB, GXL, GXM)

Targets Meson GXBB/GXL/GXL 64bit platforms and if possible Meson6/Meson8/Meson8b 32bit platform.

## Phase 1

Upstream target:
 * hw random : Merged for 4.8, merged in linux 4.8-rc1 tree
 * reset : Merged for 4.8, merged in linux 4.8-rc1 tree
 * pwm : Merged for 4.9
 * pwm-pinctrl : Merged for 4.9
 * pwm-clocks : Merged for 4.9
 * watchdog : Merged for 4.8, merged in linux 4.8-rc1 tree
 * AO clock : Merged for 4.9
 * scpi : Merged for 4.10
 * mbox : Merged for 4.9
 * gxl support : Initial merged for 4.10
 * i2c : Merged for 4.9
 * spifc : Merged for 4.9

Phase 1 is expected to be complete for 4.9

## Phase 2

Upstream target:
 * gxl support : Merged for 4.10
 * gxm support : Merged for 4.10
 * WiFi on P200/A95X : Merged for 4.10
 * WiFi on P230 : Merged for 4.10
 * Internal PHY for GXL : Merged for 4.10

Phase 2 is expected to be complete for 4.10

## Phase 3

Upstream target:
 * DRM : RFC submitted for 4.10
 * Audio : On-going

# mangOH Green + WP8548 + MDM9615

## Phase 1

Upstream target:
 * pinctrl : Merged for 4.8, merged in linux 4.8-rc1 tree
 * clk : Merged for 4.9, merged into linux 4.9-rc1 tree
 * pmic : Merged for 4.9
 * usb hsic : Submitted for 4.8, won't be merged, will be replaced by Stephen Boys HSIC rework
 * arm-soc : Merged for 4.8, merged in linux 4.8-rc1 tree
 * arm-soc-dt : Submitted v4 for 4.9, merged in 4.10
 * wp + mangoh dt : Submitted v3 for 4.9, vendor prefix merged, merged for 4.10

Phase 1 is expected to be complete for 4.10

## Phase 2

This should include further support of the MDM9615 with:
 * cpufreq
 * cpuidle
 * runtime pm
 * audio