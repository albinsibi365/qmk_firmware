# split_g473

A custom wired split mechanical keyboard powered by an STM32G473CET6 microcontroller.

The keyboard is currently under development, with the left half being tested independently.

* Keyboard Maintainer: albinsibi365
* Hardware Supported: Custom STM32G473CET6 PCB
* Hardware Availability: Personal DIY project

## Hardware

- 5x7 keyboard matrix
- ROW2COL diode direction
- Rotary encoder with pushbutton
- Native USB-C connection
- Split UART connection (planned)
- TFT display (planned)

## Building the Firmware

To compile the matrix testing keymap:

    qmk compile -kb split_g473 -km matrix_test

For information about QMK setup and development, see the [official QMK documentation](https://docs.qmk.fm/).