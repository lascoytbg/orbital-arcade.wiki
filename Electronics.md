# Electronics

### Hardware
- ESP32 WROOM-32 / NODEMCU-ESP32 DEVKIT1 (30-pin)
- 241-LED circular WS2812 matrix
- 1.28\" IPS round TFT (GC9A01)
- Rotary encoder (CLK / DT / SW)
- Single play button
- Cheerful Electronics OPL2 Audio Board (YM3812) - **optional**
- Piezo buzzer / speaker
- SD card reader (SPI, shared bus with TFT)

### LED matrix
Outer → center: **60, 48, 40, 32, 24, 16, 12, 8, 1** (total 241).  
Classic Orbital timing mode is locked to the **60 / 40 / 24** rings.  
Obsession uses every ring except the single center LED.


### Display note (important)
The **GC9A01 is SPI-only**. It does not support I2C.

Many modules label the SPI pins as **SDA** and **SCL**, which makes them look like I2C devices. They are still SPI:
- **SDA** = SPI data (MOSI)
- **SCL** = SPI clock (SCK)

### 30-pin ESP32 DEVKIT1

![ESP32 DEVKIT1 30-pin pinout](https://github.com/lascoytbg/orbital-arcade/blob/main/electronics/image.jpg)

Colors: blue = SPI/TFT, green = SD, orange = OPL2, purple = encoder, red = play button, yellow = WS2812.

### Full pinout
| Function | GPIO | Notes |
|----------|------|-------|
| TFT CS | 5 | |
| TFT DC | 2 | |
| TFT RST | 4 | |
| TFT MOSI | 23 | TFT only (VSPI) |
| TFT SCK | 18 | TFT only (VSPI) |
| SD MOSI (TX2) | 17 | SD only (HSPI). Silkscreen **TX2** on this board |
| SD SCK | 12 | SD only (HSPI). Strapping pin, used as clock so it idles low |
| SD MISO | 19 | SD only |
| SD CS | 13 | |
| WS2812 data | 27 | |
| Play button | 32 | Active low, INPUT_PULLUP |
| Encoder CLK | 34 | Input-only, needs external pull-up |
| Encoder DT | 33 | |
| Encoder SW | 35 | Input-only, needs external 10k pull-up |
| Buzzer | 25 | |
| OPL2 A0 | 14 | Cheerful board (GPIO 16 not broken out) |
| OPL2 LATCH | 15 | Cheerful board |
| OPL2 RESET | 21 | Cheerful board |
| OPL2 DATA | 22 | Cheerful board (bit-banged) |
| OPL2 SHIFT | 26 | Cheerful board (bit-banged) |

### Separate SPI buses
The TFT and the SD card no longer share a bus.

| Bus | Device | MOSI | SCK | MISO | CS |
|-----|--------|------|-----|------|----|
| VSPI | TFT | 23 | 18 | - | 5 |
| HSPI | SD card | 17 | 12 | 19 | 13 |

D12 is a strapping pin, so it is the SD clock and idles low. Jukebox uses this split. Other sketches still use the old shared wiring until they are updated.

### Cheerful Electronics OPL2 Audio Board
| Board pin | ESP32 |
|-----------|-------|
| VCC | 3.3V (or 5V) |
| GND | GND |
| A0 | **14** |
| DATA | 22 |
| LATCH | 15 |
| SHIFT | 26 |
| RESET | 21 |

### GC9A01 wiring
| Display pin | ESP32 |
|-------------|-------|
| VCC | 3.3V |
| GND | GND |
| SCL | 18 |
| SDA | 23 |
| CS | 5 |
| DC | 2 |
| RST | 4 |

### SD card (SPI)
| SD pin | ESP32 |
|--------|-------|
| VCC | 3.3V |
| GND | GND |
| MOSI | 17 |
| MISO | 19 |
| SCK | 12 |
| CS | 13 |

### Encoder debounce (recommended)

GPIO 34 and 35 are input-only and have no internal pull-ups. For reliable CLK / DT / SW:

- 10 kΩ pull-up to 3.3 V on each of A, B, and SW
- 10 kΩ series resistor on each line
- 1N4148 diode across each series resistor (cathode toward the encoder)
- 10 nF capacitor to GND on the MCU side of each line

This matches the classic RC + diode encoder filter.
