# Gamer Reaction Monitor

A two-board ESP32-S3 system that measures a player's pulse signal with a MAX30102 sensor and the surrounding sound level with an INMP441 microphone while they play a game. The data is shown on an OLED display, used to drive LEDs and a buzzer, and sent over MQTT so it can be monitored and controlled remotely from a Node-RED dashboard.

This project was developed as a team project for 01204114 Introduction to Computer Hardware Development, Department of Computer Engineering, Faculty of Engineering, Kasetsart University. The original Thai title is "อุปกรณ์วัดความกลัวขณะเล่นเกม" (Fear-Measuring Device for Gaming). It is a classroom prototype: the happy, normal and scared states are simple threshold-based zones and are not a validated measurement of emotion (see Known limitations).

## How it works

The system has two boards that talk to each other over ESP-NOW.

The sender board reads the MAX30102 over I2C and the INMP441 over I2S. It detects heartbeats with the SparkFun library, keeps a moving average of the last 4 beats, computes a relative sound level from the microphone, and sends all of it to the receiver as a JSON packet over ESP-NOW. The packet contains the red-channel value, the IR-channel value, the current BPM, the average BPM and the sound level.

The receiver board gets the packets, shows them on the OLED, decides a zone, and drives the LEDs and the buzzer. It also connects to WiFi and publishes the data to an MQTT broker. A Node-RED dashboard subscribes to that data, and can switch the OLED and the buzzer on and off by publishing to the control topics.

## Hardware

- 2 x ESP32-S3 boards (one sender, one receiver)
- MAX30102 pulse sensor
- INMP441 I2S microphone
- SSD1306 OLED display, 128x64, I2C
- Buzzer, driven with PWM
- 3 LEDs (red, yellow, green)
- 3 220 ohms resistors
- 1 push button

## Software

Sender (Arduino IDE):

- ESP32 Arduino core
- SparkFun MAX3010x Pulse and Proximity Sensor Library (provides `MAX30105.h` and `heartRate.h`)
- Arduino_JSON

Receiver (MicroPython):

- MicroPython firmware for ESP32-S3
- `ssd1306.py` OLED driver

Dashboard:

- An MQTT broker
- Node-RED

## Wiring

See `Schematic.pdf` for the full schematic.

### Sender board:

MAX30102:

- SDA to GPIO 47
- SCL to GPIO 48
- VIN to 5V
- GND to GND

INMP441:

- WS (LRCL) to GPIO 15
- SCK (BCLK) to GPIO 2
- SD (DOUT) to GPIO 13
- L/R to GND (the code reads the left channel)
- VDD to 3.3V
- GND to GND

### Receiver board:

- SSD1306 OLED: SDA to GPIO 48, SCL to GPIO 47
- Buzzer: GPIO 5
- Red LED: GPIO 42
- Yellow LED: GPIO 41
- Green LED: GPIO 40
- Push button: GPIO 2 to GND (pull-up)

## Setup

1. Install the libraries listed above.

2. In `Firmware/`, create a file named `config.py` from the template below and fill in your own values. Do not commit this file to a public repository.

```python
WIFI_SSID    = "your-wifi-name"
WIFI_PASS    = "your-wifi-password"
MQTT_BROKER  = "broker.example.com"
MQTT_USER    = "mqtt-username"
MQTT_PASS    = "mqtt-password"
TOPIC_PREFIX = "gamer"
```

3. Upload `reciver.py`, `ssd1306.py` (both in `Firmware/reciver/`) and `config.py` (in `Firmware/`) to the receiver board. Reset the board and read the serial output. It prints a line such as `WiFi MAC address is XX:XX:XX:XX:XX:XX`. Note this address.

4. Open `Firmware/sender/sender.ino` and replace the `receiverMAC[]` array with the MAC address of the receiver from step 3. Then build and upload the sketch to the sender board.

5. Make sure an MQTT broker is running and reachable from your WiFi network. Import `NodeRed/NodeRed.json` into Node-RED, point its MQTT broker node at your broker, and open the dashboard.

## Usage

Power both boards. The receiver should connect to WiFi and to the MQTT broker. When you place a finger on the MAX30102, the OLED changes from "NO FINGER" to the live display.

Press the button to switch the display mode:

- Mode 0: a graph of the pulse signal, labeled with the current BPM.
- Mode 1: a graph of the sound level.
- Mode 2: a face icon that matches the current zone (happy, normal or scared).

The receiver chooses a zone from the red-channel value and the sound level, and lights an LED and plays a sound when the zone changes:

- Shock (shock sound): the sound level changes by 20 or more between two consecutive packets. This check has priority over the others.
- Happy (green LED, happy sound): red-channel value of 30000 or below.
- Normal (yellow LED, normal sound): red-channel value above 30000 and below 32000.
- Scared (red LED, scary sound): red-channel value of 32000 or above.

The receiver's main loop runs about every 200 ms, which limits how often the display and the MQTT data are updated.

## MQTT topics

All topics start with the `TOPIC_PREFIX` value from `config.py`.

- `TOPIC_PREFIX/HR` (published by the receiver): the raw red-channel value from the MAX30102. This is not the BPM.
- `TOPIC_PREFIX/MIC` (published by the receiver): the relative sound level.
- `TOPIC_PREFIX/OLED` (subscribed by the receiver): 1 turns the display on, 0 turns it off.
- `TOPIC_PREFIX/BUZZER` (subscribed by the receiver): 1 turns the buzzer on, 0 turns it off.

## Project structure

- `Firmware/sender/sender.ino`: Arduino sketch for the sender board. Reads the MAX30102 and the INMP441 and sends the data to the receiver over ESP-NOW.
- `Firmware/reciver/reciver.py`: MicroPython script for the receiver board. Receives the data, drives the OLED, LEDs and buzzer, handles the button, and publishes to and subscribes from the MQTT broker.
- `Firmware/reciver/ssd1306.py`: SSD1306 OLED driver.
- `Firmware/config.py`: WiFi and MQTT settings. Keep your own credentials out of a public repository.
- `NodeRed/NodeRed.json`: Node-RED dashboard flow.
- `Schematic.pdf`: wiring schematic.
- `LICENSE.txt`: MIT license.

## Known limitations

- The zones are decided from the raw red-channel value with fixed thresholds (30000 and 32000), not from the BPM. The thresholds were not calibrated per person and were not checked against a reference heart-rate device. Raw optical readings depend on finger placement, pressure and ambient light.
- The labels happy, normal and scared are an illustrative mapping of these zones, not a validated emotion measurement.

## Troubleshooting

- Check that all connections match the wiring section.
- Open the serial monitor on each board (the sender runs at 115200 baud) and read the error messages. If the sender reports that the sensor was not found, recheck the MAX30102 wiring and its I2C address (0x57).
- If the receiver gets no data, check that `receiverMAC[]` in `sender.ino` matches the receiver's MAC address. ESP-NOW also needs both boards on the same WiFi channel, and the receiver follows the router's channel, so if packets still do not arrive, check the channel on both boards.
- If MQTT does not connect, check that the broker is running and reachable, and that the broker address and credentials in `Firmware/config.py` are correct.
- If WiFi does not connect, check the SSID and password in `Firmware/config.py`. The ESP32 supports 2.4 GHz networks only.

## License

This project is released under the MIT License. See the `LICENSE.txt` file. Third-party libraries keep their own licenses.

## Acknowledgements

- SparkFun Electronics, for the MAX3010x sensor library and example code. Beat detection uses its `heartRate.h`.
- The MicroPython community, for the libraries and support.

## Authors

- นายณภัทร โพธิบัวทอง
- นายภูธเรศ ลาภาวชิรากูล
- นายภูริวัฒน์ พาหุสุวัณโณ
- นายวนกร เวศร์ภาดา
