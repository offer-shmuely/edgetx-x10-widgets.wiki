# BattCheck

Flight battery widget for models with a **cells sensor** (for example FrSky FLVSS, `Cels`).
It shows the charge percent and the voltage of every cell, so a weak cell is easy to spot.

**Requires EdgeTX 2.12.2 or newer.** On older versions the widget only shows an "unsupported" message.

![BattCheck full screen](https://raw.githubusercontent.com/wiki/offer-shmuely/edgetx-x10-widgets/images/battcheck/bc1.png)

## What it shows
* **Main voltage**: the lowest cell, or the total pack voltage (your choice)
* **Charge percent**: calculated from the lowest cell, according to the battery type
* **One small battery per cell** (up to 8 cells), with the live voltage. A white triangle marks the lowest cell
* **Lowest seen**: the lowest cell voltage since the last telemetry reset, also recorded while the widget is off screen
* **Cell spread (dV)**: the difference between the highest and the lowest cell
* **No data**: the values turn grey and blink

### Colors
* Charge bar: green from 40%, orange 30% to 39%, red below 30%
* Cells: compared to the highest cell, from green (equal) to red (0.2V or more below it)

## Options
| Option | Values |
|---|---|
| Cells Sensor | a sensor that reports the individual cells (default: `Cels`) |
| Text Color | any color (default: yellow) |
| Show Voltage as | `Single Cell (average)` shows the lowest cell, `Total Voltage` shows the whole pack |
| Battery Type | LiPo, LiPo-HV (high voltage), Li-Ion, LifePO4 |

![BattCheck settings page](https://raw.githubusercontent.com/wiki/offer-shmuely/edgetx-x10-widgets/images/battcheck/settings.png)

Battery Type
![BattCheck battery type options](https://raw.githubusercontent.com/wiki/offer-shmuely/edgetx-x10-widgets/images/battcheck/settings-battery-type.png)

Show Voltage as
![BattCheck show voltage options](https://raw.githubusercontent.com/wiki/offer-shmuely/edgetx-x10-widgets/images/battcheck/settings-show-voltage.png)

## Layouts
The layout is selected automatically according to the widget size.
* **Top bar**: percent, voltage and a small battery icon
* **1/8 screen**: charge bar with voltage and percent
* **Smaller sizes up to 1/4 screen**: voltage, charge bar, percent and the cells
* **Tall half screen and full screen**: gauge, details and the cells. Screens narrower than 800 pixels show fewer details in the tall half layout

### 800x480 screen
Full screen is shown above.

Two quarter screens (left) and a half screen (right)
![BattCheck quarter and half screen, 800x480](https://raw.githubusercontent.com/wiki/offer-shmuely/edgetx-x10-widgets/images/battcheck/bc2.png)

Smaller widgets
![BattCheck small widgets, 800x480](https://raw.githubusercontent.com/wiki/offer-shmuely/edgetx-x10-widgets/images/battcheck/bc3.png)

### 480x320 screen
Full screen, showing the total pack voltage
![BattCheck full screen, 480x320](https://raw.githubusercontent.com/wiki/offer-shmuely/edgetx-x10-widgets/images/battcheck/bc4.png)

Quarter screen (left) and half screen (right)
![BattCheck quarter and half screen, 480x320](https://raw.githubusercontent.com/wiki/offer-shmuely/edgetx-x10-widgets/images/battcheck/bc5.png)

Four widgets: single cell (left) and total voltage (right)
![BattCheck four widgets, 480x320](https://raw.githubusercontent.com/wiki/offer-shmuely/edgetx-x10-widgets/images/battcheck/bc6.png)
