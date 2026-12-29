# Smart Home Automation System

A smart home model that reacts to fire, gas and heat by itself, and lets the user control a window, a laundry rack and a light from a phone. The goal is a home that is safer and easier to use, for example for older people.

Bachelor's final project in Telecommunications, Badji Mokhtar University, Annaba (2026). Grade: 15.5/20.

[![Watch the demo](https://img.youtube.com/vi/82-5VDjDhzA/hqdefault.jpg)](https://youtu.be/82-5VDjDhzA)

## What it does

| Situation | Reaction |
|---|---|
| Fire detected | Water pump and alarm start |
| Gas detected | Fan and alarm start |
| Temperature above 30 °C | Fan starts |
| It gets dark | Light turns on |
| Rain | Rain level is shown in the phone app |
| Command from the phone | Window, laundry rack or light changes |

The LCD screen shows the gas, fire, motion, temperature, fan and pump states.

## How it works

The system has two boards that work separately:

- **Arduino UNO:** reads the safety sensors and reacts without internet.
- **ESP8266:** connects to Wi-Fi and to the Blynk phone app.

So the fire and gas reactions still work if the Wi-Fi is down.

## Circuits

**Arduino UNO**

![Arduino circuit](circuits/arduino-uno.png)

The diagram shows the LCD in 4-bit mode. The code uses an I2C LCD (address `0x27`).

**ESP8266**

![ESP8266 circuit](circuits/esp8266.png)

## Pins

| Arduino UNO | Pin | | ESP8266 | Pin |
|---|---|---|---|---|
| DHT11 (temperature) | 2 | | Window servo | GPIO 5 (D1) |
| PIR (motion) | 3 | | Laundry rack servo | GPIO 4 (D2) |
| Flame sensor | 4 | | Light | GPIO 14 (D5) |
| Buzzer | 5 | | Rain sensor | A0 |
| Fan relay | 6 | | | |
| Pump relay | 7 | | | |
| MQ-2 (gas) | 8 | | | |
| Light | 9 | | | |
| LDR (light level) | A0 | | | |

## Run it

1. Install the Arduino IDE and add ESP8266 board support.
2. Install the libraries: `LiquidCrystal_I2C`, `DHT sensor library`, `Blynk`.
3. Upload `arduino_uno/arduino_uno.ino` to the Arduino UNO.
4. In Blynk, create a template with these virtual pins: `V1` window, `V2` laundry rack, `V3` rain level, `V5` light.
5. In `esp8266/esp8266.ino`, set your own Blynk template ID, token, Wi-Fi name and password. Never publish them.
6. Upload it to the ESP8266.

## Files

```
arduino_uno/arduino_uno.ino   safety sensors, alarms, LCD
esp8266/esp8266.ino           phone control and rain level
circuits/                     circuit diagrams
```

## Limits

- It is a model, not a certified safety system.
- The motion sensor is only shown on the screen. It does not start an alarm.
- The laundry rack does not move by itself when it rains. The user moves it from the phone.

## Next steps

- Move the laundry rack automatically when it rains
- Send a phone notification when fire or gas is detected

## Team

Team of 3 students, led by Isra Bousba (wiring, assembly and help with the code).
