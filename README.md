# Binkygoči — a virtual chicken for the LilyGO T-Display-S3 Touch (free demo)

![Binkygoči screens](docs/screens/overview.png)

Raise a chicken from an egg on a tiny ESP32-S3 touch screen. Keep the egg warm and turn it, help the chick
hatch, then feed it, play with it, keep the coop clean and watch it grow into a young hen.
It lives in real time, sleeps at night, reacts to the weather and calls you when it needs something.

**This is the free demo.** It ends when your chicken grows into a young hen (about four weeks of real time).
You can keep playing with her afterwards, but she won't grow any further.

> **Full version:** egg laying and new generations with real genetics and a family tree, the broody hen and her
> chicks, a farm with garden and compost, five more games, Wi-Fi with live weather and the clock set automatically,
> a web page, visits between two devices and more → **https://michalpour.gumroad.com/l/binkygoci**

[Čeština níže / Czech version: README.cs.md](README.cs.md)

## What's in the demo

- Egg → hatching → chick → chicken → young hen, in real time. The chicken keeps living while the device sleeps.
- Nine needs (food, water, sleep, cleanliness, fun, company, warmth, health, discipline), moods and illnesses
- Day and night, weather, and rare events: a hawk over the yard, the neighbour's cat, a rainbow after rain
- Two places to live (coop and yard), three mini-games, a shop with treats, medicine and decorations
- Procedural pixel-art chickens in 8 colours with different patterns and combs. Every chicken is unique.
- Synthesised sounds and a chicken voice that changes as she grows
- English and Czech (Settings → Language)
- Low power: the screen turns off by itself, and on a battery the board sleeps deeply and wakes up when the chicken calls

## What you need

| Part | Notes |
|---|---|
| **LilyGO T-Display-S3 Touch** | ESP32-S3, 16 MB flash, 8 MB PSRAM, 1.9" 320×170 touch screen. It must be the **Touch** version. |
| USB-C data cable | Many cheap cables are charge-only and won't work. |
| *Optional:* MAX98357A I2S amplifier + small 4–8 Ω speaker | For sound. Without it the game is silent but works fine. |
| *Optional:* 3.7 V LiPo battery | Connects to the board's battery connector and charges over USB-C. |

Wiring and the full pinout: **[docs/HARDWARE.md](docs/HARDWARE.md)**

## Install

### Web installer (easiest, no software needed)

1. Open **https://pouicz.github.io/binkygoci-demo/** in **Chrome or Edge** on a computer.
2. Connect the board with a USB-C data cable and click **Install**.
3. Pick the port (usually "USB JTAG/serial debug unit") and confirm.

If the board isn't detected, hold **BOOT** (bottom button), press and release **RST** (the small button on the side),
then release **BOOT** and try again.

### esptool (command line)

Download `binkygoci-demo-vX.Y.Z.bin` from [Releases](../../releases) and write it at address 0:

```
pip install esptool
esptool.py --chip esp32s3 --baud 921600 write_flash 0x0 binkygoci-demo-v1.1.0.bin
```

## Controls

| Action | How |
|---|---|
| Move between the coop and the yard | Swipe left / right |
| Menu (care, games, shop, settings) | Top button (**KEY**) |
| Back | Top button, or the green arrow |
| Call the chicken to you | Bottom button (**BOOT**), short press, or tap the "chicken is in the …" bubble |
| Turn the screen off | Bottom button, long press. On a battery the board then sleeps deeply. |
| Set the clock | Tap the clock in the top bar |
| Chicken's card (age, needs, tips) | Tap the little card in the top-right corner |
| Egg | Rub it to keep it warm, draw circles to turn it, hold your finger on it to candle it |

**Set the clock after the first start.** The demo has no Wi-Fi, so it can't get the time from the internet.
The board keeps time while it's asleep or running on battery. If it loses power completely, set the clock again.

## FAQ

**Will installing the demo erase anything?** On a new board, let the web installer erase the device. When you
update the demo later, don't erase it: the save is kept in the board's own flash and survives firmware updates.

**My chicken got ill / sad.** Check her card (top-right). It tells you what she needs. Medicine is in the shop.

**The screen is dark.** The screen turns off by itself after a while (Settings → Screen off). Touch the screen or
press a button to wake it up.

**Is this a Tamagotchi?** No. It's an original virtual pet game. "Tamagotchi" is a trademark of Bandai, and this
project has nothing to do with it.

## License

The demo firmware is free to download, install and share **unchanged** for personal, non-commercial use.
Screenshots and documentation: CC BY-NC 4.0. See [LICENSE](LICENSE).

© 2026 Michal Pour
