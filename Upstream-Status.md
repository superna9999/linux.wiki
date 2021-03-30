# Oxford Semiconductor OXNAS Platform

OX820/PLX820 Based devices are needed for upstreaming/testing, please contact narmstrong(at)baylibre.com
If somehow it's possible to get Documentation on registers, I'll be happy to sign any NDA in order to improve upstream support.

## Phase 1

Targets only the OX810SE SoC.

Upstream target:
 * pinctrl : Present since 4.8
 * clock : Present since 4.7
 * clocksource : Present since 4.8
 * arm-soc : Present since 4.7
 * arm-soc-dt : Present since 4.7
 * reset : Present since 4.7

Phase 1 is complete as for 4.8.

## Phase 2

 * Initial 0X820 support
  * clocksource : Merged for 4.9, merged into linux 4.9-rc1 tree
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

Outdated: see http://linux-meson.com

## Phase 1

Upstream target:
 * hw random : Present since 4.8
 * reset : Present since 4.8
 * pwm : Merged for 4.9, merged into linux 4.9-rc1 tree
 * pwm-pinctrl : Merged for 4.9, merged into linux 4.9-rc1 tree
 * pwm-clocks : Merged for 4.9, merged into linux 4.9-rc1 tree
 * watchdog : Present since 4.8
 * AO clock : Merged for 4.9, merged into linux 4.9-rc1 tree
 * scpi : Merged for 4.10
 * mbox : Merged for 4.9, merged into linux 4.9-rc1 tree
 * gxl support : Initial merged for 4.10
 * i2c : Merged for 4.9, merged into linux 4.9-rc1 tree
 * spifc : Merged for 4.9, merged into linux 4.9-rc1 tree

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
 * DRM : CVBS Merged for 4.10
 * DRM : HDMI Merged for 4.12
 * Mali : Mali support merged for 4.11
 * CEC : CEC support merged for 4.14
 * SoC Information : Merged for 4.14

# mangOH Green + WP8548 + MDM9615

## Phase 1

Upstream target:
 * pinctrl : Present since 4.8
 * clk : Merged for 4.9, merged into linux 4.9-rc1 tree
 * pmic : Merged for 4.9, merged into linux 4.9-rc1 tree
 * usb hsic : Submitted for 4.8, won't be merged, will be replaced by Stephen Boys HSIC rework
 * arm-soc : Present since 4.8
 * arm-soc-dt : Submitted v4 for 4.9, merged in 4.10
 * wp + mangoh dt : Submitted v3 for 4.9, vendor prefix merged, merged for 4.10

Phase 1 is expected to be complete for 4.10

## Phase 2

This should include further support of the MDM9615 with:
 * cpufreq
 * cpuidle
 * runtime pm
 * audio