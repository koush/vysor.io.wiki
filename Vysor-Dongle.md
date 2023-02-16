# Mac
If you have a Mac (Mac Monterey and above) you will need a dongle.


# Windows
Due to limitations in Windows bluetooth, Vysor needs an off the shelf USB dongle to control iOS devices. The Vysor Dongle can also be used on Mac and Linux for improved bluetooth performance, but it is not required.

# Types of dongles
There are two types of dongles with different pros and cons. You can learn more below, or if you don't care about the details, pick one of these:

<a href='https://www.amazon.com/gp/product/B07TSJHTSY/ref=as_li_tl?ie=UTF8&tag=vysor-20&camp=1789&creative=9325&linkCode=as2&creativeASIN=B07TSJHTSY&linkId=4001eb67d05e1962884dfb2a19652e3e'><img src="https://user-images.githubusercontent.com/73924/128390597-70726f10-0db9-4e56-a5aa-0a98382d6331.jpg" width="20%" height="20%" /></a> <a href='https://www.amazon.com/gp/product/B08ZCYQMBW/ref=as_li_tl?ie=UTF8&tag=vysor-20&camp=1789&creative=9325&linkCode=as2&creativeASIN=B08ZCYQMBW&linkId=775d6e4c658b0fd229647937a4d0be82'><img src="https://user-images.githubusercontent.com/73924/128389781-33d7e729-8ef2-42cd-8e60-be3e7e3aeb32.jpg" width="29%" height="29%" /></a>


## Dongle Types

### NRF52840

 * Pros
   * Smaller
   * No driver necessary
 * Cons:
   * More expensive ($10-$25)
   * Some models must be manually flashed.
 * [Flashing Instructions](https://github.com/koush/vysor.io/wiki/Vysor-Dongle#nrf52840-flashing-instructions)

### ESP32

 * Pros
   * Cheaper ($7-$10)
   * Easy to flash
 * Cons
   * Requires [driver installation on Windows](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)
 * [Flashing Instructions](https://github.com/koush/vysor.io/wiki/Vysor-Dongle#esp32-flashing-instructions)

# Recommended Dongles

These dongles have been tested and confirmed to work with Vysor. Some can plug into a standard USB port, while others will require a micro-USB cable. (Verify the linked model on Amazon, as the actual products in the links may change or become unavailable)

NRF52840 Dongles|Flashed through Vysor|Dongle or Cabled|Price
----------------|---------------------|----------------|-----
[MakerDiary (with case)](https://www.amazon.com/gp/product/B07TSJHTSY/ref=as_li_tl?ie=UTF8&tag=vysor-20&camp=1789&creative=9325&linkCode=as2&creativeASIN=B07TSJHTSY&linkId=4001eb67d05e1962884dfb2a19652e3e)|Yes|Dongle|$25
[MakerDiary](https://www.amazon.com/gp/product/B07MJ12XLG/ref=as_li_tl?ie=UTF8&tag=vysor-20&camp=1789&creative=9325&linkCode=as2&creativeASIN=B07MJ12XLG&linkId=f605bba54d82f73ebff617d96bfedc3a)|Yes|Dongle|$20
[Nordic NRF52840](https://www.nordicsemi.com/Products/Development-hardware/nrf52840-dongle)|**NO**|Dongle|$10+shipping

ESP32 Dongles|Flashed Through Vysor|Dongle or Cabled|Price
----------------|---------------------|----------------|-----
[VKLSVAN ESP32](https://www.amazon.com/gp/product/B07T6J3PXZ/ref=as_li_tl?ie=UTF8&tag=vysor-20&camp=1789&creative=9325&linkCode=as2&creativeASIN=B07T6J3PXZ&linkId=c7ddc18802cc528cfe17d07f554fb411)|Yes|Cabled|$8
[JZK ESP32](https://www.amazon.com/gp/product/B071JR9WS9/ref=as_li_tl?ie=UTF8&tag=vysor-20&camp=1789&creative=9325&linkCode=as2&creativeASIN=B071JR9WS9&linkId=9fb64adc456073a65e436a032601e6ac)|Yes|Cabled|$9
[HILetGo ESP32 pinless](https://www.amazon.com/gp/product/B077KJNVFP/ref=as_li_tl?ie=UTF8&tag=vysor-20&camp=1789&creative=9325&linkCode=as2&creativeASIN=B077KJNVFP&linkId=4b9fa47d277fd227cb13211025d85384)|Yes|Cabled|$13

<!---[ESP32 Dongle (with case)](https://www.amazon.com/gp/product/B08ZCYQMBW/ref=as_li_tl?ie=UTF8&tag=vysor-20&camp=1789&creative=9325&linkCode=as2&creativeASIN=B08ZCYQMBW&linkId=775d6e4c658b0fd229647937a4d0be82)|Yes|Dongle|$13--->



# ESP32 Flashing Instructions

Flashing of the ESP32 is done within the Vysor desktop app automatically. But, if it fails you can use [esptool](https://github.com/espressif/esptool) to flash it manually.

Partitions:
 * [bootloader](https://app.vysor.io/native/dongle/esp32/bootloader.bin)
 * [partition_table](https://app.vysor.io/native/dongle/esp32/partition-table.bin)
 * [vysor-dongle-esp32.bin](https://app.vysor.io/native/dongle/esp32/vysor-dongle-esp32.bin)

```sh
./esptool -p [serialport: eg /dev/cu.usbserial-0001 or COM4] -b 460800 --before default_reset --after hard_reset --chip esp32  write_flash --flash_mode dio --flash_size detect --flash_freq 40m 0x1000 bootloader.bin 0x8000 partition-table.bin 0x10000 vysor-dongle-esp32.bin
```

# NRF52840 Flashing Instructions

Please be aware that the MakerDiary and official Nordic dongles have different flashing instructions.

## MakerDiary Dongle

 * Unplug the dongle, press and hold the dongle button, and insert the dongle into the computer. The LED should be lit. If the dongle has no case, there are two LEDs, one of which is power, and both should be lit.
 * If the LED is not lit, double click the button. The primary LED should now be lit, indicated that the device started the Bootloader.

At this point, a removable storage drive should show up on your computer, For example, MakerDiary dongles will be named MDK_DONGLE.

Copy this [UF2 flash file](https://app.vysor.io/native/dongle/nrf52840_mdk_dongle/zephyr.uf2) onto the storage to flash the dongle. After copying, the dongle will automatically reboot and the drive will disconnect.

## Nordic Dongle

<img width="701" alt="image" src="https://user-images.githubusercontent.com/73924/128673284-e286f07a-425b-403d-ba1e-126ba8265263.png">

 * Plug in the device. Press the Reset button to get into the bootloader. The reset button is sideways, next to the regular white switch. See diagram above.

Flash this [hex flash file](https://app.vysor.io/native/dongle/nrf52840dongle_nrf52840/zephyr.hex) using [nRF Connect Programmer](https://www.nordicsemi.com/Products/Development-tools/nRF-Connect-for-desktop/Download#infotabs).

<img src="https://user-images.githubusercontent.com/73924/128673645-aa86ebea-051a-4e3c-b824-fd0fe3b47de7.png" width="30%" height="30%">