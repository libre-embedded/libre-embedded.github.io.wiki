# BOM

## Raspberry Pi

* [Pi 4 Model B - 1 GB](https://www.adafruit.com/product/4295)
* [Poe+ HAT](https://www.adafruit.com/product/5058)
* [Touch Display 2](https://www.adafruit.com/product/6079) *not yet tested*
* [Camera Module 3 NoIR](https://www.adafruit.com/product/5659) *not yet tested*

## Amazon

## Audio

TODO: need to put "DAC Pro" hat vs. Pi 4 built-in audio out head to head.

* [2x 3W class D 5V amp](https://www.amazon.com/gp/product/B00LODGV64/)
* [2" 4 Ohm 3W Speaker](https://www.amazon.com/gp/product/B01CHYIU26/)
* [8 Ohm 3W Speaker (1)](https://www.amazon.com/gp/product/B0D8PQM8MZ/)
* [8 Ohm 3W Speaker (2)](https://www.amazon.com/gp/product/B0D8PMS31C/)

### Power

Nominally powered via PoE, but can be switched to WiFi and paired with a simple passive-PoE battery pack.

* [48V boost](https://www.amazon.com/gp/product/B0CZ8C9X1T/) (for a passive-PoE battery pack option)
* [12v 7ah Sealed Lead Acid](https://www.amazon.com/ExpertPower-EXP1270-Rechargeable-Lead-Battery/dp/B003S1RQ2S/) (other options could work)
* [RJ45 Breakout](https://www.amazon.com/Teansic-Breakout-Headers-Connector-Horizontal/dp/B0B2P8WFXD/) (should make custom board at some point)

# Touch Display v1 Woes

([product docs](https://www.raspberrypi.com/documentation/accessories/display.html#raspberry-pi-touch-display))

* https://forums.raspberrypi.com/viewtopic.php?t=323865
* https://forums.raspberrypi.com/viewtopic.php?t=323603
* https://www.reddit.com/r/raspberry_pi/comments/rbuegr/raspberry_pi_7_touchscreen_not_accepting_touch/?rdt=33063
* https://forums.raspberrypi.com/viewtopic.php?t=344265
* https://github.com/raspberrypi/linux/blob/004a1de4f5d866c7a62e6f96ac10bdd908c2d28c/arch/arm/boot/dts/overlays/README#L4200

Made some minor `config.txt` mods and eventually everything worked.
