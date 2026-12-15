# 🐣 Arduino Based Automated Incubator

An Arduino Uno–based incubator controller that uses a **DHT11** sensor to monitor temperature and humidity, and automatically switches a heating bulb and a circulation fan through a relay module to keep the chamber within a safe temperature band. Live readings and system status are shown on a 16x2 I2C LCD.

> Course project for **EEE 3506 – Microprocessor & Interfacing Sessional**, Department of EEE.

![Hardware setup](images/hardware-setup.png)

---

## ✨ Features

- Measures **temperature and humidity** inside the incubator chamber
- Accurate and reliable readings for gathering environmental data
- **Automatic heater and fan control** using hysteresis thresholds
- **16x2 LCD** shows temperature, humidity and system status continuously
- Sensor failure detection with an error message on the display
- Low-cost, low-power and modular, suitable for poultry or lab use

---

## 🧰 Components

| Component | Purpose |
|-----------|---------|
| Arduino Uno | Main microcontroller |
| DHT11 sensor | Temperature and humidity sensing |
| 2-channel 5V relay module | Switches the bulb and the fan |
| 220V 40W AC incandescent bulb | Heat source |
| Fan | Spreads heat evenly through the chamber |
| 16x2 LCD with I2C backpack (address `0x27`) | Displays readings and status |

---

## 🔌 Circuit Diagram

![Circuit diagram](images/circuit-diagram.png)

*Fig. 1: Circuit diagram of the project (Proteus).*

### Pin Mapping

| Arduino Pin | Connected To |
|-------------|--------------|
| D2 | DHT11 data pin |
| D3 | Relay channel 1 (heater bulb) |
| D4 | Relay channel 2 (fan) |
| SDA / SCL | I2C LCD |

---

## ⚙️ How It Works

The DHT11 sends digital temperature and humidity data to the Arduino, which makes real-time decisions based on the current conditions:

1. When the temperature drops **below the lower threshold**, the relay turns on the **incandescent bulb** to add heat. The **fan** runs alongside it to spread the heat across the whole chamber.
2. When the temperature reaches the **upper threshold**, the bulb and fan are turned off and the chamber cools naturally.
3. The LCD continuously shows temperature, humidity and system status (`Heater & Fan ON` or `System Stable`).
4. If the sensor returns an invalid reading, the system reports a sensor read error.

| Parameter | Value |
|-----------|-------|
| Heater/fan turn **ON** below | 36.0 °C |
| Heater/fan turn **OFF** at or above | 38.0 °C |
| Loop interval | 2 seconds |
| Relay logic | Active LOW |

### Flowchart

![Flowchart](images/flowchart.png)

*Fig. 2: Flow chart of the system.*

---

## 💻 Code Overview

| Code | Description |
|------|-------------|
| `#define DHTPIN 2`<br>`#define DHTTYPE DHT11` | Assigns digital pin 2 to the DHT11 and defines the sensor type |
| `DHT dht(DHTPIN, DHTTYPE);` | Creates the DHT sensor object |
| `#define RELAY_HEATER 3`<br>`#define RELAY_FAN 4` | Digital pins for the heater and fan relays |
| `LiquidCrystal_I2C lcd(0x27, 16, 2);` | Sets up the I2C LCD at address `0x27` with 16 columns and 2 rows |
| `TEMP_ON_THRESHOLD = 36.0`<br>`TEMP_OFF_THRESHOLD = 38.0` | Temperature thresholds for hysteresis control |
| `bool systemOn = false;` | Tracks whether the heater and fan system should be active |
| `void setup()` | Initializes serial monitor, DHT sensor, relay pins and LCD, and sets the relays to OFF |
| `pinMode(...)` | Sets the heater and fan relay pins as `OUTPUT` |
| `digitalWrite(RELAY_HEATER, HIGH);`<br>`digitalWrite(RELAY_FAN, HIGH);` | Relays start HIGH (OFF) because they are active LOW |
| `lcd.init(); lcd.backlight();` | Initializes the LCD and turns on the backlight |
| `lcd.print("Incubator Ready");` | Startup message shown for 2 seconds |
| `void loop()` | Main loop that reads the sensor and controls the devices |
| `dht.readTemperature()`<br>`dht.readHumidity()` | Reads temperature and humidity from the DHT11 |
| `if (isnan(...))` | Validates sensor data and skips the cycle if the read failed |
| `if (temperature < TEMP_ON_THRESHOLD)`<br>`else if (temperature >= TEMP_OFF_THRESHOLD)` | Logic to turn the system ON or OFF |
| `digitalWrite(...)` | Drives the heater and fan according to `systemOn` (active LOW) |
| `lcd.setCursor(0, 1); lcd.print(...)` | Shows `Heater & Fan ON` or `System Stable` on the second line |
| `delay(2000);` | Waits 2 seconds before the next cycle |

---

## 🖥️ Proteus Simulation

| System start | Temperature below threshold | Temperature above threshold |
|:---:|:---:|:---:|
| ![Proteus startup](images/proteus-startup.png) | ![Proteus below threshold](images/proteus-below-threshold.png) | ![Proteus above threshold](images/proteus-above-threshold.png) |
| LCD shows `Incubator Ready` | `T:34.0C H:67%` → `Heater & Fan ON` | `T:39.0C H:67%` → `System Stable` |

---

## 🔧 Hardware Implementation

| System start | Temperature below threshold | Temperature above threshold |
|:---:|:---:|:---:|
| ![Hardware startup](images/hardware-startup.png) | ![Heater on](images/hardware-heater-on.png) | ![System stable](images/hardware-system-stable.png) |
| `Incubator Ready` | `T:36.4C H:57%` → `Heater & Fan ON` | `T:39.2C H:51%` → `System Stable` |

![Hardware setup](images/hardware-setup.png)

*The prototype built inside an insulated box, with the bulb and fan mounted in the chamber.*

---

## 🌍 Assessment of Considered Issues

- **Public health:** Maintains optimal incubation conditions for disease-free hatching of poultry, reducing zoonotic infection risk. In biomedical settings, it helps prevent microbial growth caused by poor temperature or humidity control.
- **Safety:** Sensor or IC malfunctions can cause inaccurate readings, so robust component testing and fail-safe mechanisms are essential.
- **Cultural:** Supports traditional poultry farming in rural areas by adding automation while respecting existing practices.
- **Societal:** A low-cost smart system that empowers small-scale farmers, vocational institutions and students, supporting economic resilience, food security and technical education.
- **Legal:** As an electronic system it should comply with national electrical safety standards (e.g. BSTI in Bangladesh, CE in Europe). It does not process personal data.
- **Environmental and sustainability:** Consumes minimal power and can run on renewable sources such as solar energy, which suits remote and off-grid areas.

### Sustainability Highlights

- Open-source hardware, reusable in other projects
- Modular design for easy repairs and upgrades
- Extremely low power requirement (milliwatt range for the control electronics)
- Can be powered by USB, solar panels or rechargeable batteries
- Budget-friendly: entire system under **$20**
- Encourages innovation in low-resource, rural settings
- Enables local manufacturing and maintenance
- Easily scalable and adaptable to different user needs

---

## 👥 Authors

| ID | Name | Role |
|----|------|------|
| ET231028 | Tanzim Ahmed | Team Leader |
| ET231029 | Abdullah Jaman | Member |

**Supervisor:** Dr. Sikder Sunbeam Islam

---

## ⚠️ Safety Note

This project switches **220V AC mains** through a relay. Use proper insulation, enclosures and fusing, and have the wiring checked by someone experienced before powering it on.
