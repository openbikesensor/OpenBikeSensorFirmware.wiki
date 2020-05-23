# Development

## Flash with esptool (Ubuntu)

* Install esptool:
  ```bash
  git clone git@github.com:espressif/esptool.git
  cd esptool/
  ```
* Download the newest [release](https://github.com/Friends-of-OpenBikeSensor/OpenBikeSensorFirmware/releases).
* Connect a microUSB cable directly to the ESP32 (the USB-C port at the case is only for charging the battery)
* Detect the correct port:
  ```bash
  ls /dev/ttyUSB*
  ```
* Run the flash command:
  ```bash
  ./esptool.py \
    --chip esp32 \
    --port /dev/ttyUSB0 \
    --baud 921600 \
    --before default_reset \
    --after hard_reset write_flash \
    0x10000 ~/Download/OpenBikeSensorFirmware.ino.esp32.bin
  ```