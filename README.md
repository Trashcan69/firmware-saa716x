### TechnoTrend Premium DVB S2-6400 Firmware

This package contains the firmware for the
TechnoTrend Premium S2-6400 Twin HD TV card.

git clone https://github.com/Trashcan69/firmware-saa716x.git
# firmware-saa716x

Firmware for the **TechnoTrend Premium S2-6400 Twin HD** DVB-S2 TV card.

## Contents

This package provides the firmware files required by the SAA7160-based TechnoTrend S2-6400:

- `dvb-ttpremium-fpga-01.fw`
- `dvb-ttpremium-loader-01.fw`
- `dvb-ttpremium-st7109-01.fw`

## Installation

Install the Debian package:

```bash
sudo apt install ./firmware-saa716x_0.3_all.deb
```

The firmware is installed under `/lib/firmware/technotrend/`. Compatibility links are provided directly under `/lib/firmware/`.

## Source

The Debian source package and Git repository are maintained at:

https://git.jueling.de/trashcan/firmware-saa716x.git

## License

See [`debian/copyright`](debian/copyright) for copyright and license information.
```
