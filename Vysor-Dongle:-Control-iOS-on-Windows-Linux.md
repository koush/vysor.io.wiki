Due to limitations in Windows bluetooth, Vysor needs a USB dongle to control iOS devices. There are two types of dongles that have have different pros and cons:

### NRF52840
 * Pros
   * Smaller
   * Supports emulating a mouse and keyboard over USB
   * No driver necessary
 * Cons:
   * More expensive ($10-$20)

### ESP32
 * Pros
   * Cheaper ($7-$10)
   * Easy to flash
 * Cons
   * Does not support emulating a mouse and keyboard over USB
   * Requires driver installation on Windows

# Recommended Dongles

These dongles have been tested and confirmed to work with Vysor.

NRF52840 Dongles|Flashed through Vysor|Dongle or Cabled|Price|Store
----------------|---------------------|----------------|-----|-----
[MakerDiary](https://www.amazon.com/gp/product/B07MJ12XLG/ref=as_li_tl?ie=UTF8&tag=vysor-20&camp=1789&creative=9325&linkCode=as2&creativeASIN=B07MJ12XLG&linkId=f605bba54d82f73ebff617d96bfedc3a)|Yes|Dongle|$20|Amazon
[MakerDiary (with case)](https://www.amazon.com/gp/product/B082K94118/ref=as_li_tl?ie=UTF8&tag=vysor-20&camp=1789&creative=9325&linkCode=as2&creativeASIN=B082K94118&linkId=ece7341bafe61a07bc1cbf84f170ef81)|Yes|Dongle|$25|Amazon
[Nordic NRF52840](https://www.nordicsemi.com/Products/Development-hardware/nrf52840-dongle)|No|Dongle|$10+shipping|Direct

