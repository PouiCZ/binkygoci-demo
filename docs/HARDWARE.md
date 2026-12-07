# Hardware and pinout

Binkygoči runs on the **LilyGO T-Display-S3 Touch** and needs nothing else. Sound and a battery are optional.

## Board

| | |
|---|---|
| MCU | ESP32-S3R8, dual core 240 MHz |
| Flash / PSRAM | 16 MB / 8 MB (OPI) |
| Display | 1.9" ST7789, 320 × 170, 8-bit parallel bus |
| Touch | CST816 capacitive (I2C) |
| Buttons | BOOT (GPIO 0, bottom), KEY (GPIO 14, top), RST (side) |
| Battery | JST 1.25 mm connector, charger on board, voltage on GPIO 4 |

> The non-touch T-Display-S3 runs the firmware too, but you can't play without the touch screen.

## Sound: MAX98357A I2S amplifier (optional)

| MAX98357A | T-Display-S3 |
|---|---|
| VIN | 5V (or 3V3; it's quieter) |
| GND | GND |
| DIN | **GPIO 1** |
| BCLK | **GPIO 2** |
| LRC | **GPIO 3** |
| GAIN | not connected (9 dB) |
| SD | not connected (on the usual breakout it is pulled up, so the amplifier is always on) |

Connect a 4–8 Ω, 2–3 W speaker to the amplifier's **+ / −** terminals.
Set the volume in **Settings → Sound**. The amplifier draws a few mA even when silent. If battery life matters,
connect SD to a free GPIO that the firmware can drive LOW, or leave the amplifier out.

```
   T-Display-S3                 MAX98357A
  ┌────────────┐               ┌─────────┐
  │        5V  ├───────────────┤ VIN     │
  │       GND  ├───────────────┤ GND     │      ┌──────────┐
  │    GPIO 1  ├───────────────┤ DIN   + ├──────┤ speaker  │
  │    GPIO 2  ├───────────────┤ BCLK  − ├──────┤ 4–8 Ω    │
  │    GPIO 3  ├───────────────┤ LRC     │      └──────────┘
  └────────────┘               └─────────┘
```

## Battery (optional)

Any single-cell 3.7 V LiPo with a **JST 1.25 mm** plug. Check the polarity before you plug it in, because plugs
on cheap cells are often reversed. A 900 mAh cell lasts about two days of play, or weeks with the screen off.
The board charges it over USB-C.

On a battery, a long press of the bottom button turns the screen off and puts the board into deep sleep.
It wakes up every 15 minutes to look after the chicken and only turns the screen on when she needs you.

## Full pinout used by the firmware

| GPIO | Function | Note |
|---|---|---|
| 0 | BOOT button | bottom button, active LOW |
| 1 | I2S DIN → amplifier | optional |
| 2 | I2S BCLK → amplifier | optional |
| 3 | I2S LRC → amplifier | optional, strapping pin (fine as an output) |
| 4 | Battery voltage | 1:2 divider, on board |
| 5 | LCD RST | on board |
| 6 | LCD CS | on board |
| 7 | LCD DC | on board |
| 8 | LCD WR | on board |
| 9 | LCD RD | on board |
| 14 | KEY button | top button, active LOW |
| 15 | LCD/peripheral power enable | must be HIGH, on board |
| 16 | Touch INT | on board, also wakes from deep sleep |
| 17 | I2C SCL (touch) | on board |
| 18 | I2C SDA (touch) | on board |
| 21 | Touch RST | on board |
| 38 | LCD backlight (PWM) | on board |
| 39–42, 45–48 | LCD data D0–D7 | on board |

Free pins on the headers that the demo doesn't use: 10, 11, 12, 13, 43, 44.

## Power use (measured)

| State | Current |
|---|---|
| Screen on, playing | ~60–70 mA |
| Deep sleep | ~1–2 mA (board's own regulator and charger included) |
