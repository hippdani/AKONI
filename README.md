# AKONI
AKONI - Accesible keypad operated network interface. A Open Source Feature Phone

# Feature List
- 4G
- WiFi Hotspot
- Chat like SMS
- Call
- SD card storage
- Contact synchronization. Possibly manually via SD Card
- MP3 Player
  - Speaker, 3.5mm audio jack and Bluetooth
- Calendar (ultimately with iCal synchronization for Google calendar, outlook etc.)
- Alarm
- Notes
- Flashlight
- USB C charging
## Optional:
- NO or very basic camera
- GPS tracks: average speed / pace, distance (sports applications), tracks exportable as .gpx to SD card
- GPS navigation: the only viable option i see is a text based turn-by-turn navigation, hosted on a server. Relying on a web service sounds bad, but if its open source everyone could set one up if the original goes offline.

# Hardware

A piPico 2W is the heart of the phone and controls the 4G (Quectel EG25-G, possibly in PCI-e format card) and WiFi (Quectel FC20) Modules via UART AT commands. 
The 4G Module EG25-G does bring GPS to the table, maybe a simple web service could bring turn by turn navigation to this phone.
The GPS also eliminates the need for areal time clock, the internal clock of the pi pico with occasional GPS syncs will suffice.
According to 
[this WiFi application note](https://www.quectel.com/content/uploads/2024/02/Quectel_EC2x_SeriesEG25-G_Wi-Fi_Application_Note_V1.2-1-4.pdf?utm_source=chatgpt.com) the 
EC2x series and EG25-G (except 128 MB RAM + 128 MB ROM versions) 
support WiFi hotspots in conjunction with the FC20 Series /FC21. Arduino makes PCIe boards for The EG25-G and EC200A (TPX00201). The later is the cheaper European version without GPS

At least one I2S DAC is needed. Switching between headphones and speaker can be one via an integrated switch in the 3.5mm jack.
At least one I2S ADC for the microphone is needed.
The TLV320AIC3104 incorporates this in one device with I2C controllable features.

Charging circuit: ?

Display: approx. 2", approx. 240x320

Micro SD Card interface: ?

Flash memory: ? (maybe none, use SD card for everything, including contacts, SMS, notes, ...)




