# EMIS (Energy Monitoring IoT Sensors) SDK

<!-- ditronix-project-overview -->
EMIS is a retained ESP32 evaluation project for energy-monitoring sensors and serial-connected control interfaces.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Project overview](https://docs.ditronix.net/projects/emis/) · [Code docs](https://docs.ditronix.net/code/EMIS-Energy-Monitoring-IoT-Sensors/) · [GitHub Wiki](https://github.com/DitroniX/EMIS-Energy-Monitoring-IoT-Sensors/wiki) · [Board updates (GitHub Wiki)](https://github.com/DitroniX/EMIS-Energy-Monitoring-IoT-Sensors/wiki/Updates) · [Discussions](https://github.com/DitroniX/EMIS-Energy-Monitoring-IoT-Sensors/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Board at a glance

| What it offers | Details |
| --- | --- |
| Status | Evaluation board; no longer supported. |
| Controller | ESP32-based monitoring and test firmware. |
| Interfaces | RS-232, RS-485 and MODBUS-related development. |
| Inputs and outputs | Current/voltage sensing, relay and opto interfaces. |
| Development | Bring-up and individual device-test examples. |
<!-- /ditronix-project-at-a-glance -->

EMIS features include ESP32 GTIL RS232 RS485 MODBUS RELAY EEPROM OPTO CT Clamp Current Voltage



UPDATE: 20th April 2026.  This evaluation board is no longer supported.

![Display-Type-B](https://ditronix.net/wp-content/uploads/2022/09/EMIS-1-2209-103-PCB-Populated-scaled.jpg?raw=true)

Remember!
- Our SDKs are WeMos D1 Mini flashing compatible
- Set the BOARD to ESP32 DEV Module (or similar).
- You can also set the BAUD rate to 921600 to speed up flashing.
- The SDK does NOT need external power to flash.  It will take Power from the USB 5V.
*You may though need to provide external DC for power up all the SDK functions.*

The purpose of our test code is to cycle through the various main functions of the board as part of bring up testing.

All test code is OPEN SOURCE and although is is not intended for real world use, it may be freely used, or modified as needed.  It is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.


## Purchase

Check the DitroniX website for EMIS boards, kit options and compatible accessories. Check the eBay store for current listings.

<p align="center"><a href="https://ditronix.net/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/DitroniX%20Shop.png" alt="DitroniX Shop" width="49%"></a> <a href="https://www.ebay.co.uk/usr/ditronixuk"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/eBay%20Shop.png" alt="DitroniX eBay Store" width="49%"></a></p>

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](Code/) for firmware and sketches | [Discussions](https://github.com/DitroniX/EMIS-Energy-Monitoring-IoT-Sensors/discussions) for questions and feedback |
| [Datasheets and information](Datasheets%20and%20Information/) for hardware documentation | [Issues](https://github.com/DitroniX/EMIS-Energy-Monitoring-IoT-Sensors/issues) for bug reports and fixes |
| [Certification](Certification/) for project and component records | [Contact DitroniX](https://ditronix.net/contact/) |
| [Project wiki](https://github.com/DitroniX/EMIS-Energy-Monitoring-IoT-Sensors/wiki) for setup and technical guidance | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>

<!-- codex-root-tree -->
## Firmware and code tree

```text
Code/
├── EMIS_1_Test_Code_I2C_Scanner_EEPROM/
├── EMIS-1_Test_Code_Calibrate_Current_Sensor/
├── EMIS-1_Test_Code_CT_Clamp/
├── EMIS-1_Test_Code_CT_OLED/
├── EMIS-1_Test_Code_DCV_IN_Voltage/
├── EMIS-1_Test_Code_NTC_Temperature/
├── EMIS-1_Test_Code_OLED/
├── EMIS-1_Test_Code_Relay/
├── EMIS-1_Test_Code_RGB_LED/
├── EMIS-1_Test_Code_VDC_IN_Voltage/
├── EMIS-1_Test_Code_Wifi/
```

See `Code/` for the complete firmware and example sources.
<!-- /codex-root-tree -->
