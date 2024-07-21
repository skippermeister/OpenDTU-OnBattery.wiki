## This fork differs from the OpenDTU-onBattery from https://github.com/helgeerbe/OpenDTU-OnBattery in the following points:

### 1. Pylontech Batterie connected via RS485 using two different RS485 Modules
* Type1: a module with a simple MAX3485 or SP3485 Chip, needs RX, TX and RTS (/RE DE)

![image](https://github.com/skippermeister/OpenDTU-OnBattery/assets/146529906/a41976ad-1472-47c9-988e-e0eec42b27fd)

* Type2: a TTL to RS485 module with an automatic self driven /RE DE logic. Needs only RX and TX lines

![image](https://github.com/skippermeister/OpenDTU-OnBattery/assets/146529906/a6e2610b-6773-4c88-8bd6-4c21b732e79a)

The implementation supports more than one Pylontech battery connected via RS485. The batteries must be linked to each other via the link ports and the master battery is connected to the Type 1 or Type 2 RS485 adapter via the RS485 port.
The following constellations have been successfully tested so far:
* _1x US2000C_
* _1x US3000C_
* _2x US5000_

### 2. Daly BMS module integrated as an additional battery provider.
Connection options:
* RS232 (RX and TX)
* Type 1 RS485 - a module with a simple MAX3485 or SP3485 Chip, needs RX, TX and RTS (/RE DE)
* Type 2 RS485 - a TTL to RS485 module with an automatic selfdriven /RE DE logic. Needs only RX and TX lines

### 3. Charger from Meanwell instead of Huawei. Supported are:
* Meanwell NPB-450-24 (not tested)
* Meanwell NPB-750-24 (not tested)
* Meanwell NPB-1200-24 (not tested)
* Meanwell NPB-1700-24 (not tested)
* Meanwell NPB-450-48 (tested)
* Meanwell NPB-750-48 (not tested)
* Meanwell NPB-1200-48 (tested)
* Meanwell NPB-1700-48 (not tested)

When initializing the MeanWell module, an attempt is made to set Bid 10 (EEP_OFF) of the Meanwell charger in the SYSTEM_CONFIG register. This prevents the EEPROM from being damaged early by the periodic writing of the current values.
Unfortunately this is not yet implemented on my charger.

### 4. Automatic control of the DC connection between the Pylontech battery and a Hoymiles inverter
for power generation at night. Contains a logic for controlling 2 MosFET transistors via 2 GPIO pins with pre-charge function for pre-charging the inverter's input capacitors (soft start).

If the parameters PRE_CHARGE_PIN and FULL_POWER_PIN are in the platformio.ini or platformio_override.ini or in the pin_mapping.json 
`"batteryConnectedInverter":{ "pre_charge":-1, "full_power":-1 },`
be set to -1, then the handling of the MosFETs is ignored and the DPL works just like in the original OpenDTU-onBattery

### 5. Modules configurable via macros
in the platform-override.ini (compilation required)

### 6. Zero Export to Grid PI controller
for up to 2 Hoymiles inverters per day.

### 7. Automatic charging of the Pylontech battery with the Meanwell charger
using excess solar power. Integrated security features.
* Temperature monitoring
* SOC monitoring
* Over and under voltage monitoring.
* Monitoring request of charge from the battery (Pylontech's Immediately Charge Request below 5%-9% and 9%-13%)
* Monitoring long-term discharge (>30 no charge) 

If the MeanWell charger is switched off in the LiveView of the WebGUI, the automatic charging system monitors the battery. If the battery requests a FullChargeRequest or ImmediatelyChargeRequest, the Meanwell charger charges the battery during the day to 
* up to 100% for FullChargeRequest 
* and to the value of Battery.Stop_Charging_BatterySoC_Threshold for ImmediatellyChargeRequest.

The Daly BMS is integrated in the same manner but not fully tested.

### 8. LED_Strip Module
for LED strips with 2 pieces of WS2812 LEDs as status display for network and inverter.

If the Led_Single or Led_Strip module is deactivated in platformio_override.ini, the Led tab is hidden in the WebGUI under Settings->Hardware

### 9. Display_Graphic module extension
ePaper display and preparation for a software SPI (not tested).

If the Display_Graphic module is deactivated in platformio_override.ini, the Display tab is hidden in the WebGUI under Settings->Hardware

### 10. ModbusDTU module
to simulate either a Fronius Smart Meter TS 65A-3 or an original DTU via ModusIP (both not yet finally tested)

### 11. PowerMeter module runs in an own task
The PowerMeter module is now asynchron to the main Scheduler loop and implemented as in original OpenDTU-onBattery. The PowerMeter module no longer blocks the program flow. It is tested with Shelly3EM via HTTP and with a SDM630 emulator (self-developed with esphome) via RS485.

A SoftwareSerial Port is used to connect an Eastron SDMxxx. However, in platform_override.ini you can switch to hardware serial port 2 (USE_POWERMETER_SERIAL2, but not recommended)
I changed the library EspSoftwareSerial (from Version 8.0.2) and it is now part of the included libraries. My tests have shown that port 0 can be used as a TX port on the ESP32. To do this, I adapted the isValidPin function in SofwareSerial.h.
Here too I support the two RS485 adapters (Type 1 and Type 2). The handling of transmitter activation for Type 1 is handled by the EspSoftwareSerial library or uart in the case of HardwareSerial.

The SMA_HM module can be activated via a macro switch in platformio_override.ini (USE_SMA_HM) and is deactivated by default. The SMA_HM module is still running in the main loop in the scheduler. Changes still need to be made and tests carried out here.

### 12. Add an additional parameter for Sunrise and Sunset
Now you can select between the 5 options for sunrise and sunset
* Standard dawn (90.8°)
* Nautical dawn (102°)
* Civil dawn (96°)
* Astronomical dawn (108°)
* Special angle for sun rise (60..120°) and sun set (60..120°)