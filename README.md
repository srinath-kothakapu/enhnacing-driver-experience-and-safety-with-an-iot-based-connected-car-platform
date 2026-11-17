# Integrated Sensor Network for Vehicle Environment Detection

![CI](https://github.com/srinath-kothakapu/vehicle-environment-detection/actions/workflows/ci.yml/badge.svg)

An Arduino Uno prototype that monitors the environment in a vehicle cabin. It reads a DHT11 (temperature and humidity) and three digital modules: an MQ gas sensor, an IR sensor for nearby objects and an LDR for light/dark. It shows the values on a 16x2 LCD, switches an alert LED and two logic outputs, and can send the readings to ThingSpeak through an ESP8266.

This was our final-year B.Tech project in Electronics and Communication Engineering at Sreenidhi Institute of Science and Technology, Hyderabad. It was a team project.

The sketch here is a cleaned-up reconstruction of the code listing from our project report. Some of the Wi-Fi and ThingSpeak helper code in the report was missing or broken, so I rewrote it in ESP8266 AT-command style. The report didn't say which pins the gas, IR and LDR modules used, so those pins are marked in the code as "verify". If you build it, check the code and wiring against your own hardware first. GitHub Actions compiles the sketch for an Uno on every push (with the placeholder `secrets.h.example`). That only shows the code compiles, not that the wiring or sensors work.

![Assembled prototype](docs/images/prototype_overview.jpg)

## What it does

The idea was to combine several cheap sensors on one small microcontroller, do simple threshold and on/off checks, show the status locally and upload the data so you can see it remotely. It's a learning prototype, not an automotive safety system and not an air-quality instrument.

What the firmware uses from each sensor:

- **DHT11:** temperature in °C and humidity in %. Both go on the LCD and are compared with fixed demo limits.
- **MQ-2 gas module:** only the digital output. LOW means `GAS DETECT`. It does not calculate a gas concentration.
- **IR module:** digital output. LOW means `IR DETECT` and switches an output.
- **LDR module:** digital output. HIGH means no light and switches an output.

Which level is "active" depends on the actual breakout board and how its comparator is set, so check each module yourself.

```text
 DHT11 ---------------+
 MQ-2 digital out ----+
 IR digital out ------+--> Arduino Uno --> 16x2 LCD, alert LED, logic outputs
 LDR digital out -----+         |
                                | SoftwareSerial AT commands
                                v
                             ESP8266 --Wi-Fi/HTTP--> ThingSpeak
```

Each pass of the loop:

1. Read temperature and humidity, then the gas, IR and LDR inputs.
2. If the DHT11 gives an invalid value, show a sensor error and skip this pass.
3. Set the outputs for dark and IR, and show the values and the gas/IR flags on the LCD.
4. Check the limits and the digital inputs. Each active condition turns on the alert LED and shows its message.
5. Send the values and the raw digital levels to ThingSpeak, then wait for the next update.

The LCD shows humidity, temperature, gas and IR status. The LDR state shows up only through the alert message and the `MOT1` output.

## Alerts

The limits and the upload time are in [`firmware/vehicle_env_detection/vehicle_env_detection.ino`](firmware/vehicle_env_detection/vehicle_env_detection.ino):

| Condition | LCD message | What happens |
|---|---|---|
| Humidity above 80 % | `HUMIDITY HIGH` | alert LED |
| Temperature above 40 °C | `TEMP HIGH` | alert LED |
| Gas output LOW | `GAS DETECT` | alert LED, gas flag on LCD |
| IR output LOW | `IR DETECT` | alert LED, `MOT2` on |
| LDR output HIGH | `NO LIGHT` | alert LED, `MOT1` on |

ThingSpeak fields: 1 = humidity, 2 = temperature, 3 = raw gas level, 4 = raw IR level, 5 = raw LDR level.

The sketch waits 15 s between uploads, which fits a free ThingSpeak account. `MOT1` and `MOT2` are just logic outputs. Don't connect lamps, motors or anything else that draws real current directly to the Arduino pins; that needs drivers, isolation, fuses and a power design rated for a vehicle.

## Photos and example readings

These are photos of our prototype and example LCD and ThingSpeak screens. The values are examples, not calibration data or tested safety limits.

| Normal operation | Gas alert |
|---|---|
| ![Normal LCD readings](docs/images/prototype_lcd_normal.jpg) | ![Gas alert on the LCD](docs/images/lcd_gas_detected.jpg) |

| Low light | ThingSpeak charts |
|---|---|
| ![Low-light state on the LCD](docs/images/lcd_no_light.jpg) | ![ThingSpeak charts for the prototype](docs/images/thingspeak_charts.png) |

From our project notes: 31 % humidity and 32.7 °C while the gas input was active, and 32 % humidity and 32.2 °C with no alerts. These are single observations, not a proper evaluation.

## Pins

The gas, IR and LDR input pins were not in the original report listing, so they are marked "verify" in the sketch.

| Part / signal | Uno pin | Notes |
|---|---|---|
| LCD RS, EN, D4–D7 | 13, 12, 11, 10, 9, 8 | Arduino `LiquidCrystal`, parallel |
| ESP8266 RX, TX | 2, 3 | `SoftwareSerial`; cross with the module's TX and RX |
| DHT11 data | A0 | |
| Alert LED | 4 | with a resistor |
| `MOT1` (dark output) | 5 | HIGH when the LDR says no light |
| `MOT2` (IR output) | 6 | HIGH when the IR module detects something |
| `MOT3` | 7 | set as output but not used |
| Gas module out | A1 | verify pin and polarity |
| IR module out | A2 | verify pin and polarity |
| LDR module out | A3 | verify pin and polarity |

Parts in our prototype:

- Arduino Uno (ATmega328P)
- DHT11 module
- MQ gas sensor module with digital output
- IR module with digital output
- LDR module with digital output
- 16x2 LCD (parallel)
- ESP8266 with AT firmware
- alert LED, resistors, wires and regulated supplies

Check the voltage and current of each board. The Uno is 5 V but the ESP8266 pins are not 5 V tolerant, so use a level shifter on every signal to the ESP8266 and give it a supply that can handle its current peaks.

## Build and set up

You need the Arduino IDE, an Uno, the Adafruit DHT sensor library (plus Adafruit Unified Sensor if your version asks for it), and for uploads an ESP8266 with AT firmware and a ThingSpeak channel. `LiquidCrystal` and `SoftwareSerial` come with the IDE.

1. Clone the repo and open `firmware/vehicle_env_detection/vehicle_env_detection.ino`.
2. Install the DHT library and whatever it depends on.
3. Copy [`secrets.h.example`](firmware/vehicle_env_detection/secrets.h.example) to `secrets.h` in the same folder and put in your Wi-Fi name, password and ThingSpeak write key.
4. Never commit `secrets.h` or show the key in screenshots.
5. Check the three "verify" pins and all outputs, and the ESP8266 serial connection and levels.
6. Select the Uno and the port, compile and upload.
7. Open the serial monitor at 9600 baud to see the Wi-Fi messages. The ESP8266 link also runs at 9600.

The sketch tries to join Wi-Fi at start-up. If that fails several times it carries on reading sensors and showing alerts locally, but nothing gets uploaded until Wi-Fi and the credentials are fixed.

## ThingSpeak

Make a channel with at least the five fields above and put its write key in `secrets.h`. The sketch sends a plain HTTP request to `api.thingspeak.com` on port 80 with AT commands. That's fine for a classroom prototype but it isn't secure, so don't send anything sensitive or use a key you need to protect on a network you don't trust.

Fields 3–5 are digital pin levels, not calibrated gas, distance or light values. The chart labels should say so.

## Files

```text
firmware/vehicle_env_detection/
  vehicle_env_detection.ino  the sketch with the ESP8266 AT helpers
  secrets.h.example          template; your own values go in secrets.h
  secrets.h                  local only, not committed
docs/images/                 prototype and screen photos
```

## Limitations

- It is a prototype and a reconstruction from a report listing, not a reviewed or automotive-qualified design.
- The gas input is just the digital threshold output of a cheap module. It can't tell which gas it is or how much, so it is not a CO detector or a life-safety device.
- How the IR and LDR inputs behave depends on the module, its adjustment, the pin and the active level. Those pins still need checking.
- The temperature and humidity limits are hard-coded demo values, and the sensors aren't calibrated.
- The alert routine blocks for 1.5 s per message. With several alerts active, one pass takes a while. It's not a real-time controller.
- `MOT3` isn't used, and there is no real light or motor driver.
- The Wi-Fi upload is plain HTTP on port 80 with no real security design.

Only use it for learning and supervised bench demos. Don't rely on it to protect people, detect dangerous gas or control anything in a real vehicle.

## Team

This was a team project for our final-year B.Tech in ECE at Sreenidhi Institute of Science and Technology, Hyderabad. The repo has the reconstructed sketch and photos of the prototype.

My part: I did most of the work on this project. I can add my teammates by name here if everyone agrees on how to credit it.

## What I would do next

- Check the pin map against the real prototype and document it.
- Do repeatable bench tests and calibration checks, and write down the sensor limits.
- Replace the blocking delays with non-blocking timing.
- Use a secure connection and better secret handling for the cloud upload.
- Add timestamped local logging and maybe a proper database-backed dashboard.
- Review the electrical design and the safety requirements before even thinking about a real vehicle.
