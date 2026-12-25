# Trance PIXEL-LED

## Overview

Pixel LED is simply a Trance model that can control a spi led strip. It is designed to be directly plugged into a wall charger. It features an infrared sensor so it could be integrated with infrared remote controls.

It is designed as a controller replacement for a Chinese Stringlight type. The Stringlights are awesome, but the shipped controller is of a bad quality.

![pixel-led-stringlight.jpg](pixel-led-stringlight.jpg)

## Sponsorship

[PCBWay](pcbway.com) was so kind to sponsor pcb production of revision 1.0 in development of this device. I quickly wanted to review their services here.

All the pcbs i recieved were up to specification and of good quality. I was suprized an honored to recieve such a sponsoring for such a small project. I admire how PCBWay invests in OpenSource electronics, especially with their project sharing platform.

## Remote

Currently there is only one Remote implemented in the Code. This remote is shipped with these [WS8212 Globe stringlights](aliexpress.com/item/1005009844838768.html), and normally interfaces with that controller.

There are firmware versions with and without the infrared Remote.

## Firmware

The firmware is built with PlatformIO, this handles all dependencies automatically.

For flashing press the button on the device and plug the USB plug into the computer while keeping the button pressed. By this the microcontroller connects to the computer and expexts a software to be flashed.

## Housing

The housing features a stress relief. The file housing/housing.3mf has case as well as the lid of the case for 3D Printing. It is designed for a 0.4 Nozzle and 0.2 Layer height.

![pixel-led-case.jpg](pixel-led-case.jpg)
