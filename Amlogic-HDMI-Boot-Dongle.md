![](hdmi-amlogic-boot-dongle.jpg)

Schematics of the modified HDMI Display Emulator dongle :
[hdmi-amlogic-boot-dongle.pdf](hdmi-amlogic-boot-dongle.pdf)

The original emulator I bought at : https://s.click.aliexpress.com/e/bnNfDBb6
I only changed the A1 pin from GND to VCC.

The idea is to heat up the A1 pin (pin 2 of the AT24 EEPROM) and lift it to disconnect it from the PCB (using a fine needle as a lever might help here), then solder a wire to the the VCC pin (pin 8 of the AT24 EEPROM).

The amlogic BootROM reads 8bytes at the EEPROM address 0x52, offset 0xf8 (248). If the 8bytes content is `boot@USB` it will force USB boot mode. You should be able force SDCard with `boot@SDC` and eventually `boot@SPI` for SPI.
To flash the EEPROM (the linux kernel needs to have the CONFIG_EEPROM_AT24 enabled for the eeprom node to be available below), simply connect the dongle to the HDMI port while linux is running, and add a new i2c device on the hdmi i2c port:
```
cd /sys/bus/i2c/devices/i2c-0
echo 24c02 0x52 > new_device
cd *-0052
echo -n "boot@USB" | dd of=eeprom bs=1 seek=248 count=8
dd if=eeprom bs=1 skip=248 | hexdump
```
in my tests, the last byte was not flashed correctly... so I did:
```
echo -n "B" | dd of=eeprom bs=1 seek=255 count=1
```