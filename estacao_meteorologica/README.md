# 🌦️ Arduino Mini Weather Station

🇺🇸 English | [🇧🇷 Português](README.pt-BR.md)

![Arduino](https://img.shields.io/badge/Arduino-UNO-00979D?logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-Arduino-00599C?logo=cplusplus&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

> 🥉 **3rd place at the 13th Science Circuit of Public Schools of the Federal District, Brazil (2024)**

## 📖 About

A compact, low-cost weather station built for the research project **"The impacts of urban tree cover on thermal comfort in Paranoá and surroundings"**, from Centro Educacional 01 do Itapoã, developed by a team of students guided by teachers.

**Research question:** how does the lack of trees affect thermal comfort in Paranoá and Itapoã?

**My role:** I developed the Arduino measurement system.

![Prototype inside a wooden box](images/prototipo.jpg)

## 🗓️ Timeline

| When | What happened |
|---|---|
| August 2024 | Device running and field measurements (Aug 30) |
| 2024 | 3rd place at the 13th Science Circuit |
| January 2025 | First published on GitHub |
| December 2026 | Repository reorganized, new diagram, LCD code rebuilt |

## 📊 Field results

Sites were chosen using satellite imagery and visual inspection of the vegetation.

![Temperature and humidity at six sites](images/readings-en.png)

| Site | Location | Temperature | Humidity |
|---|---|---|---|
| 1 | Itapoã, urban area | 28 °C | 45% |
| 2 | Pine Forest (Floresta dos Pinheiros) | 24 °C | 50% |
| 3 | Paranoá Ecological Park | 24 °C | 49% |
| 4 | Cleared area next to Paranoá Parque | 28 °C | 43% |
| 5 | Paranoá Parque neighborhood | 28 °C | 41% |
| 6 | Paranoá, Block 25 | 30 °C | 40% |

The two wooded sites were **4 to 6 °C cooler** and **4 to 10 percentage points more humid** than the others. As a solution, the study proposed replanting native Cerrado trees.

## ⚙️ How it works

1. The LCD shows the school name, then "Iniciando..." (starting).
2. Every 5 seconds, the **DHT22** sensor measures temperature and humidity.
3. The LCD shows temperature on the top line and humidity on the bottom line.
4. Data is also sent to the serial monitor and to a phone via **Bluetooth (HC-05)**.

| LED (pin) | Meaning |
|---|---|
| 6 | Waiting for the first reading |
| 13 | Blinks on each reading attempt |
| 5 | First reading completed |

<img src="images/app-bluetooth.jpg" alt="Readings on the Android app" width="260">

## 🧰 Components

Arduino UNO, DHT22 sensor, HC-05 Bluetooth module, 16x2 LCD with I2C adapter, LEDs, resistors, breadboard and jumper wires.

## 🔌 Circuit

![Wiring diagram](images/circuit-en.png)

| Component | Arduino pin |
|---|---|
| DHT22 data | 2 |
| HC-05 TXD | 10 |
| HC-05 RXD (through a voltage divider) | 11 |
| LCD SDA / SCL | A4 / A5 |
| LEDs | 13, 6 and 5 |

> The diagram was redrawn in 2026 to match the code. The LCD section of the code was also rebuilt in 2026, based on how the original device behaved.

## 🚀 Getting started

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. Install the libraries **DHT sensor library**, **Adafruit Unified Sensor** and **LiquidCrystal I2C**.
3. Open `estacao_meteorologica/estacao_meteorologica.ino`.
4. Select **Arduino UNO** and the port, then upload.
5. Open the serial monitor at **9600 baud**.
6. On Android, pair the HC-05 and open the **"DHT11 with Bluetooth"** app.

Code comments and on-screen messages are in Portuguese.

## 🔭 Next steps

- [ ] Automatically log the measurement history

## 📰 In the media

- [Invivo/Fiocruz on Science Circuit projects (in Portuguese)](https://www.invivo.fiocruz.br/cienciaetecnologia/circuito-de-ciencias-8/)

## 👤 Author

**Adalberto dos Santos Silva** · [GitHub](https://github.com/Ad4lberto)

## 📄 License

Released under the [MIT License](LICENSE).
