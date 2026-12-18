# EMS Bus Gateway - Through-Hole Perfboard Version

This repository contains the schematic and board layout of an **EMS Bus Gateway** that you can **build by hand on a perfboard, without having a PCB manufactured**. Together with the [EMS-ESP](https://github.com/emsesp/EMS-ESP32) firmware, it connects EMS Bus devices, such as **Buderus Logamax** boilers, to your home automation system.

It is based on the [EMS Bus Gateway by Marius Greuel](https://github.com/mariusgreuel/EMS-Bus-Gateway), which uses SMD components and a Seeed Studio XIAO ESP32C3.

![Assembled prototype on perfboard](docs/IMG_7938.JPG)

## Why this version?

The goal is to get a working prototype quickly, using common parts and a soldering iron:

- **Through-hole components only**, no SMD soldering.
- **2.54 mm grid:** The component leads are placed on a 2.54 mm grid, so the layout can be transferred hole by hole to a perfboard (pertinax).
- **Single-sided:** All traces are on the bottom side. The only connections on the top side are 4 straight wire jumpers. The layout is therefore also suitable for a home-etched, single-sided PCB.
- **ESP32-DevKitC-32D** development board, which is powered and programmed via USB.
- **Screw terminals** for the EMS bus and an optional temperature sensor.

## Building the board

The KiCad project is in the [pcb](./pcb) folder. Use the layout as a template for placing the components:

![3D view of the board layout](docs/ems-bus-gateway.png)

1. Open `pcb/ems-bus-gateway.kicad_pro` in KiCad and use the PCB editor as a placement and wiring reference. The layout measures about 99 x 71 mm, which is 39 x 28 holes.
2. Place the components as shown. Observe the polarity of the diodes, the LED, the electrolytic capacitor `C2`, and the orientation of `U1` and `Q1`. I recommend using sockets for `U1` and the ESP32 board.
3. Add the 4 wire jumpers on the top side: `+3V3`, `Tx`, `Rx` and `Temp`.
4. Make the bottom side connections by following the traces of the bottom copper layer. Keep in mind that the layout is mirrored when you look at the board from below.
5. Before you plug in the ESP32, check for solder bridges and make sure that there is no short circuit between `+3V3` and `GND`.

This is what the solder side of the prototype looks like:

![Solder side of the prototype](docs/IMG_7939.JPG)

> Note: The prototype in the pictures differs slightly from the KiCad layout, for example in the position of the connector `J1` and the wire jumpers. When in doubt, follow the KiCad project.

### Component list

| Reference | Qty | Value |
| --------- | --- | ----- |
| R1, R5 | 2 | 47k |
| R2 | 1 | 27k |
| R3, R17 | 2 | 1k |
| R4, R7, R12, R14 | 4 | 10k |
| R6 | 1 | 4.7k |
| R8 | 1 | 100k |
| R9, R10, R11, R13 | 4 | 910 Ohm (larger DIN0309 package) |
| R16 | 1 | 150 Ohm |
| C1, C10 | 2 | 10n |
| C2 | 1 | 10u, electrolytic |
| C3 | 1 | 68p |
| C4, C5 | 2 | 1n |
| C6 | 1 | 1.5n |
| C7 | 1 | 100n |
| D1, D2, D3, D6, D7 | 5 | 1N4148 |
| D5 | 1 | LED, 3 mm |
| D8 | 1 | BAT85 |
| L1, L2 | 2 | 4.7uH, axial |
| Q1 | 1 | BC337 |
| U1 | 1 | LM393, DIP-8 |
| U2 | 1 | ESP32-DevKitC-32D |
| J1 | 1 | 3-pin pluggable screw terminal, 5.08 mm |
| J5 | 1 | 2-pin pluggable screw terminal, 5.08 mm |

> Note: The file `pcb/ems-bus-gateway.csv` is an older export with SMD parts. Use the list above instead.

### Connectors and pin assignment

| Connector | Pin 1 | Pin 2 | Pin 3 |
| --------- | ----- | ----- | ----- |
| J5 (EMS bus) | EMS2 | EMS1 | - |
| J1 (temperature sensor, optional) | +3V3 | Temp | GND |

| Signal | ESP32 GPIO |
| ------ | ---------- |
| EMS Rx | 23 |
| EMS Tx | 5 |
| Temperature sensor (Dallas 1-Wire) | 18 |
| LED | 2 |

## EMS Bus background

Many Buderus devices, such as the **Buderus Logamax plus GB132 T** boiler, use a bus system called **EMS (Energy Management System)** to communicate with other devices, such as the RC30 room controller. The EMS bus is a simple two-wire serial bus that uses voltage/current modulation to transmit data. The circuit on this board converts the EMS bus voltage levels to the 3.3V levels of the ESP32. The EMS-ESP firmware decodes the EMS bus protocol and publishes the parameters of your boiler to your network via MQTT, for instance to [Home Assistant](https://www.home-assistant.io/).

## Flash the EMS-ESP firmware

The pin assignment matches a standard EMS-ESP board profile, so you can use the official pre-built firmware. There is no need to build it yourself.

1. Connect the ESP32-DevKitC to your computer via USB.
2. Download the latest firmware for the **ESP32 with 4MB flash** (`EMS-ESP-<version>-ESP32-4MB.bin`) from the [EMS-ESP releases](https://github.com/emsesp/EMS-ESP32/releases).
3. Flash it using the [EMS-ESP Flash Tool](https://github.com/emsesp/EMS-ESP-Flasher/releases).

For other methods, refer to the [EMS-ESP documentation](https://emsesp.github.io/docs/).

## Configure the EMS-ESP software

> Note: This is a quick-start guide. For detailed instructions, refer to the [EMS-ESP documentation](https://emsesp.github.io/docs/).

After flashing, the EMS-ESP software creates a local WiFi access point that you use to connect the gateway to your WiFi network:

- Power the ESP32 via USB.
- Connect to the new WiFi access point **ems-esp** using the WPA password **ems-esp-neo**.
- Open the URL <http://ems-esp.local/> in a web browser.
- Enter the username **admin** and the password **admin**.

The following configuration changes are recommended:

- In the application settings, set the **Board profile** to **BBQKees Gateway S32**. It uses the same pins as this board (LED 2, temperature sensor 18, Rx 23, Tx 5).
- In the network settings, enter the SSID and password of your local WiFi network.
- In the access point settings, disable the access point. Before you do so, ensure that the gateway has successfully connected to your local WiFi network.
- In the NTP settings, enable NTP.
- In the MQTT settings, enable MQTT and enter the IP address and credentials of your MQTT broker. If you run Home Assistant, enable **MQTT Discovery**, and set the discovery type to **Home Assistant**.
- In the security settings, create a new admin user and remove the pre-defined accounts.

As the EMS Bus Gateway is capable of manipulating the settings of your boiler and issuing arbitrary commands, it is recommended to enable the **read-only mode** in the application settings.

> WARNING: If you choose to not enable **read-only mode**, be advised that it is possible to issue powerful commands such as starting up the heater of your boiler, which may potentially damage your boiler.

## Connect the EMS Bus Gateway to your boiler

Power the gateway with a 5V USB power supply connected to the ESP32-DevKitC. Then connect the two wires of the EMS bus to the screw terminal **J5**. The polarity does not matter.

You can access the EMS bus of your boiler in one of these ways:

- **Room controller connector:** Connect a two-wire cable to the EMS connector on the front panel of the boiler, for instance the orange/brown connector named **RC** ([picture](https://github.com/mariusgreuel/EMS-Bus-Gateway/blob/main/docs/front-panel-connector.jpg)). Refer to the service manual of your boiler for details.
- **Service port:** Use a cable with a 3.5mm TRS plug on the boiler side ([picture](https://github.com/mariusgreuel/EMS-Bus-Gateway/blob/main/docs/ems-bus-gateway-service-port.jpg)) and connect only the two EMS bus wires to J5 ([pinout](https://github.com/mariusgreuel/EMS-Bus-Gateway/blob/main/docs/ems-service-plug-pinout.svg)).

> WARNING: Boilers contain mains voltage. Disconnect the boiler from the mains before you open it. You build and use this gateway at your own risk.

## References

- Original EMS Bus Gateway project: <https://github.com/mariusgreuel/EMS-Bus-Gateway>
- EMS-ESP firmware: <https://github.com/emsesp/EMS-ESP32>
- EMS-ESP documentation: <https://emsesp.github.io/docs/>

## License

The EMS Bus Gateway schematic, PCB layout, and documentation is released under the GNU GPLv3.

Copyright 2023 Marius Greuel (original project).

Modified in 2026 by [solcer](https://github.com/solcer): through-hole, single-sided layout with ESP32-DevKitC.
