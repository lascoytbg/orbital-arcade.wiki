# Libraries

Install these from the Arduino Library Manager, or from the linked repository.

### Display and LEDs
- [FastLED](https://github.com/FastLED/FastLED) — WS2812 rings
- [Adafruit GFX](https://github.com/adafruit/Adafruit-GFX-Library) — graphics primitives for the round TFT
- [Adafruit GC9A01A](https://github.com/adafruit/Adafruit_GC9A01A) — driver for the 1.28" 240×240 round display

### Audio
- [ArduinoOPL2](https://github.com/DhrBaksteen/ArduinoOPL2) — YM3812 / OPL2. Optional: the sketches detect the Cheerful board at startup and fall back to the buzzer on GPIO 25

### Storage and bus
- [SD](https://github.com/espressif/arduino-esp32/tree/master/libraries/SD) — FAT card access for Jukebox and HardwareTest (ESP32 core)
- [SPI](https://github.com/espressif/arduino-esp32/tree/master/libraries/SPI) — shared bus for the TFT and the SD card (ESP32 core)

### Input
- [Button2](https://github.com/LennartHennigs/Button2) by Lennart Hennigs — play button and encoder switch in Jukebox and HardwareTest
- [Rotary](https://github.com/KathiR/Rotary) by KAthiR — encoder in Jukebox and HardwareTest, 1 step per detent

Game sketches read the encoder directly. Jukebox and HardwareTest use Button2 + Rotary.

### Clock and settings
- [Preferences](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/preferences.html) — high scores and Clock settings, stored in NVS (ESP32 core)
- [WiFi](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/wifi.html) — Clock setup page and NTP (ESP32 core)
- [WebServer](https://github.com/espressif/arduino-esp32/tree/master/libraries/WebServer) — Clock settings page (ESP32 core)
- time.h — NTP time for the Clock (ESP32 core / C library)

### Status
Standalone game sketches are playable for mechanic testing, with encoder-switch exit, per-game high scores, and YM3812 win melodies. The combined Arcade sketch is ready for multi-game testing. Clock, Jukebox, and the generated music sketches are in their own folders. Jukebox plays VGM/IMF with correct tempo and a full-ring channel visualizer. HardwareTest and Jukebox use Button2 and Rotary.
