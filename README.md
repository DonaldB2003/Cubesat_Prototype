# 🛰️ CubeSat Prototype – Rescue Communication Network

\<p align="center">
&#x20; \<img src="[https://github.com/user-attachments/assets/c40eb6d1-0254-4549-b1b1-67029c11f4e4](https://github.com/user-attachments/assets/c40eb6d1-0254-4549-b1b1-67029c11f4e4)" alt="CubeSat Rescue Communication Network Architecture" width="850"/>
\</p>

\<p align="center">
&#x20; \<b>A low-cost emergency communication network using LoRa, Raspberry Pi, ESP32 and Arduino.\</b>
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Project-CubeSat-blue?style=for-the-badge](https://img.shields.io/badge/Project-CubeSat-blue?style=for-the-badge)"/>
&#x20; \<img src="[https://img.shields.io/badge/Communication-LoRa-orange?style=for-the-badge](https://img.shields.io/badge/Communication-LoRa-orange?style=for-the-badge)"/>
&#x20; \<img src="[https://img.shields.io/badge/Controller-Raspberry%20Pi-red?style=for-the-badge](https://img.shields.io/badge/Controller-Raspberry%20Pi-red?style=for-the-badge)"/>
&#x20; \<img src="[https://img.shields.io/badge/Status-Prototype-success?style=for-the-badge](https://img.shields.io/badge/Status-Prototype-success?style=for-the-badge)"/>
\</p>

---

# 📖 About the Project

The **CubeSat Rescue Communication Network** is a low-cost prototype designed to demonstrate how emergency messages can be transmitted from an affected area to a remote monitoring station using LoRa communication.

During natural disasters such as earthquakes, floods and cyclones, conventional communication infrastructure may become damaged or unavailable. This project explores an alternative communication approach that does not depend on mobile networks for the initial emergency message.

The system consists of three major subsystems:

- **🗼 Rescue Tower:** Allows a person to select an emergency type and transmit a distress message using LoRa.
- **🛰️ CubeSat Relay:** Receives the emergency packet, collects environmental and motion sensor data, and forwards the combined information.
- **🖥️ Ground Station:** Receives the LoRa packet using an ESP32 and sends the information to a cloud dashboard for monitoring.

The project is an educational prototype demonstrating the working principles of a satellite-based emergency communication system. It is not a space-qualified satellite.

---

# 🧩 System Architecture

\<p align="center">
&#x20; \<img src="[https://github.com/user-attachments/assets/f1cdeadf-aaf6-464f-b8ff-36e7969fd3dc](https://github.com/user-attachments/assets/f1cdeadf-aaf6-464f-b8ff-36e7969fd3dc)" alt="Communication System Block Diagram" width="850"/>
\</p>

## How the system works

1. A person selects an emergency type using the Rescue Tower.
2. The Arduino Nano generates an emergency packet.
3. The RA-02 LoRa module transmits the packet at 433 MHz.
4. The Raspberry Pi Zero W in the CubeSat relay receives the packet.
5. The CubeSat collects sensor readings from the BMP280, DHT11, MPU6050 and GPS.
6. The Raspberry Pi combines the emergency information and sensor readings into a single packet.
7. The CubeSat transmits the combined packet through LoRa.
8. The ESP32 ground station receives the packet and forwards it to the cloud dashboard.
9. The dashboard displays the received information.

---

# 🗼 1. Rescue Tower – Emergency Signal Transmitter

The Rescue Tower is the first node of the communication network. A person in trouble selects the type of emergency, and the tower repeatedly transmits a short distress packet over LoRa at 433 MHz.

\<p align="center">
&#x20; \<img src="code/rescue_tower/images/rescue_tower_photo.jpg" alt="Rescue Tower Prototype" width="320"/>
\</p>

## ℹ️ Overview

| Item            | Details                                            |
| --------------- | -------------------------------------------------- |
| Role            | Generates and transmits emergency distress packets |
| Controller      | Arduino Nano                                       |
| Radio           | RA-02 LoRa module (SX1278), 433 MHz                |
| Display         | 0.96-inch SSD1306 OLED, I2C                        |
| Input           | Push button                                        |
| Indicators      | Red LED and green LED                              |
| Antenna         | V-dipole, 2 × 17.3 cm                              |
| Emergency types | `RESCUE`, `MEDICAL`, `LOST`                        |
| Transmission    | Approximately one packet per second while sending  |

## 🧩 Components

| Component         | Purpose                                              |
| ----------------- | ---------------------------------------------------- |
| Arduino Nano      | Main controller                                      |
| RA-02 LoRa module | Wireless emergency transmission                      |
| SSD1306 OLED      | Displays emergency type and system status            |
| Push button       | Selects emergency type and starts/stops transmission |
| Red LED           | Power indicator                                      |
| Green LED         | Transmission indicator                               |
| V-dipole antenna  | 433 MHz radio transmission                           |

## 🔌 Hardware Pin Configuration

### LoRa RA-02

| RA-02 Pin | Arduino Nano Pin |
| --------- | ---------------- |
| NSS       | D10              |
| RST       | D9               |
| DIO0      | D2               |
| MOSI      | D11              |
| MISO      | D12              |
| SCK       | D13              |
| VCC       | 3.3V             |
| GND       | GND              |

> **Important:** The RA-02 is a 3.3V device. The Arduino Nano uses 5V logic, so suitable level shifting is required for the Nano's signals going into the RA-02.

### OLED, Button and LEDs

| Component   | Arduino Nano Pin |
| ----------- | ---------------- |
| OLED SDA    | A4               |
| OLED SCL    | A5               |
| Push button | D5               |
| Green LED   | D3               |
| Red LED     | D4               |

## ⚙️ Working Principle

| Button action                    | Function                                |
| -------------------------------- | --------------------------------------- |
| Short press (under 0.7 seconds)  | Cycles through RESCUE, MEDICAL and LOST |
| Long press (0.7 seconds or more) | Starts or stops transmission            |

The OLED displays the selected emergency type and the current operating state.

While transmission is active, the green LED blinks with each packet. The red LED remains on as the power indicator.

## 📦 Rescue Tower Packet Format

The tower sends a six-field comma-separated packet:

```text
msgID,millis,lat,lon,type,checksum
```

Example:

```text
1,1002,22.57,88.36,RESCUE,1003
```

| Field      | Description                                 |
| ---------- | ------------------------------------------- |
| `msgID`    | Packet counter                              |
| `millis`   | Time since the tower was powered on         |
| `lat`      | Fixed latitude value in the firmware        |
| `lon`      | Fixed longitude value in the firmware       |
| `type`     | RESCUE, MEDICAL or LOST                     |
| `checksum` | Simple value calculated as `msgID + millis` |

The tower currently uses fixed coordinates. It does not have its own GPS module.

## 📡 LoRa Settings

| Parameter        | Value                                |
| ---------------- | ------------------------------------ |
| Frequency        | 433 MHz                              |
| Spreading factor | SF7                                  |
| Bandwidth        | 125 kHz                              |
| Coding rate      | 4/5                                  |
| Payload CRC      | Disabled in the shown tower firmware |

## 💻 Source Code

**Arduino Nano firmware:**

[Open Rescue Tower Code](code/rescue_tower/rescue_tower.ino)

Libraries used:

- LoRa by Sandeep Mistry
- Adafruit GFX Library
- Adafruit SSD1306

---

# 🛰️ 2. CubeSat Relay – On-board Processing Unit

The CubeSat acts as an intermediate communication relay between the Rescue Tower and the Ground Station.

It receives the emergency packet through the RA-02 LoRa module. The Raspberry Pi Zero W processes the received data, reads the connected sensors and prepares a combined telemetry packet.

\<p align="center">
&#x20; \<img src="[https://github.com/user-attachments/assets/c1b229c7-d5f7-4fd8-88fa-bec8c888d0fe](https://github.com/user-attachments/assets/c1b229c7-d5f7-4fd8-88fa-bec8c888d0fe)" alt="CubeSat Structure" width="550"/>
\</p>

## ℹ️ Overview

| Item                    | Details                                    |
| ----------------------- | ------------------------------------------ |
| Main controller         | Raspberry Pi Zero W                        |
| Communication module    | RA-02 LoRa (SX1278)                        |
| Communication frequency | 433 MHz                                    |
| Environmental sensors   | BMP280 and DHT11                           |
| Motion sensor           | MPU6050                                    |
| Positioning module      | NEO-6M GPS                                 |
| Real-time clock         | DS3231                                     |
| Power source            | 2 × 3.7V, 2600mAh Li-ion cells in parallel |
| Antenna                 | Deployable measuring-tape antenna          |

## 🧠 On-board Computer – Raspberry Pi Zero W

\<p align="center">
&#x20; \<img src="[https://github.com/user-attachments/assets/884597f9-a8e2-4e25-a914-c30b1ea9f25b](https://github.com/user-attachments/assets/884597f9-a8e2-4e25-a914-c30b1ea9f25b)" alt="Raspberry Pi Zero W" width="420"/>
\</p>

The Raspberry Pi Zero W is used as the on-board computer. It controls the communication module, reads sensor data and processes the information before forwarding it to the ground station.

| Specification | Details                    |
| ------------- | -------------------------- |
| Processor     | Broadcom BCM2835           |
| CPU           | 1 GHz single-core          |
| RAM           | 512 MB                     |
| Wireless      | 2.4 GHz Wi-Fi 802.11 b/g/n |
| Bluetooth     | Bluetooth 4.1 and BLE      |
| Storage       | microSD card               |
| GPIO          | 40-pin GPIO footprint      |

Official product page: [https://www.raspberrypi.com/products/raspberry-pi-zero-w/](https://www.raspberrypi.com/products/raspberry-pi-zero-w/)

## 📡 LoRa Communication Module – RA-02

\<p align="center">
&#x20; \<img src="[https://github.com/user-attachments/assets/2445d713-458b-430c-b34e-dcdbed2b15d3](https://github.com/user-attachments/assets/2445d713-458b-430c-b34e-dcdbed2b15d3)" alt="RA-02 LoRa Module" width="350"/>
\</p>

The RA-02 module is based on the Semtech SX1278 LoRa transceiver. It is used to receive emergency packets from the Rescue Tower and transmit the processed telemetry packet to the Ground Station.

| Parameter         | Details |
| ----------------- | ------- |
| Module            | RA-02   |
| Chip              | SX1278  |
| Frequency variant | 433 MHz |
| Communication     | LoRa    |
| Interface         | SPI     |
| Supply            | 3.3V    |

## 🧭 Antenna System

\<p align="center">
&#x20; \<img src="[https://github.com/user-attachments/assets/6fafc4e4-1374-4dd9-bae1-6034a87575e3](https://github.com/user-attachments/assets/6fafc4e4-1374-4dd9-bae1-6034a87575e3)" alt="CubeSat Measuring Tape Antenna" width="450"/>
\</p>

A flexible metallic measuring tape is used to construct the antenna elements.

Each element is approximately 17.3 cm long. This is close to a quarter wavelength at 433 MHz.

The antenna is wrapped around the CubeSat structure to keep the prototype compact. A nichrome-wire deployment mechanism is used to release the antenna by heating and breaking its securing thread.

> The antenna dimensions are an initial design estimate. Actual antenna performance requires RF testing and tuning.

## 🌡️ Sensors and Attitude Monitoring

The CubeSat uses multiple sensors to collect environmental and motion-related information.

\<p align="center">
&#x20; \<img src="[https://github.com/user-attachments/assets/18ae4a67-b1fd-4ca9-b252-206e4094bce7](https://github.com/user-attachments/assets/18ae4a67-b1fd-4ca9-b252-206e4094bce7)" alt="CubeSat Sensor Modules" width="650"/>
\</p>

### 1. BMP280 – Pressure and Temperature Sensor

The BMP280 measures atmospheric pressure and temperature.

| Parameter    | Details                  |
| ------------ | ------------------------ |
| Measurements | Temperature and pressure |
| Interface    | I2C                      |
| I2C address  | `0x76`                   |
| Connection   | SDA and SCL              |

The Raspberry Pi calculates an approximate atmospheric altitude from the pressure reading.

### 2. DHT11 – Temperature and Humidity Sensor

The DHT11 measures the surrounding temperature and relative humidity.

| Parameter    | Details                           |
| ------------ | --------------------------------- |
| Measurements | Temperature and relative humidity |
| Interface    | Digital                           |
| GPIO pin     | BCM GPIO24                        |

### 3. MPU6050 – Accelerometer and Gyroscope

The MPU6050 is used to monitor the movement and orientation of the CubeSat prototype.

It contains a three-axis accelerometer and a three-axis gyroscope.

| Measurement      | Axis       |
| ---------------- | ---------- |
| Acceleration     | X, Y and Z |
| Angular velocity | X, Y and Z |
| Interface        | I2C        |
| I2C address used | `0x69`     |

The accelerometer readings are expressed in `g`, while the gyroscope readings are expressed in degrees per second.

### 4. NEO-6M GPS Module

The GPS module provides the position coordinates of the CubeSat prototype.

| Parameter     | Details                |
| ------------- | ---------------------- |
| Module        | NEO-6M                 |
| Interface     | UART                   |
| Serial device | `/dev/serial0`         |
| Baud rate     | 9600                   |
| Output        | Latitude and longitude |

### 5. DS3231 – Real-Time Clock

The DS3231 is included as a real-time clock module for maintaining time information.

| Parameter   | Details |
| ----------- | ------- |
| Module      | DS3231  |
| Interface   | I2C     |
| I2C address | `0x68`  |

The current `test_all3.py` code uses the Raspberry Pi system time for the Unix timestamp. The DS3231 is not read by that script.

## 🔋 Power Management

\<p align="center">
&#x20; \<img src="[https://github.com/user-attachments/assets/24afe857-c1c7-4c78-bb11-d20adc6877af](https://github.com/user-attachments/assets/24afe857-c1c7-4c78-bb11-d20adc6877af)" alt="CubeSat Battery Arrangement" width="450"/>
\</p>

The prototype uses two 3.7V, 2600mAh Li-ion cells connected in parallel.

| Parameter              | Value                 |
| ---------------------- | --------------------- |
| Cell voltage           | 3.7V nominal          |
| Capacity per cell      | 2600mAh               |
| Cell arrangement       | Parallel (1S2P)       |
| Total nominal capacity | 5200mAh               |
| Nominal energy         | Approximately 19.24Wh |

The parallel arrangement increases the available capacity while keeping the nominal voltage at 3.7V.

> Use matched cells with an appropriate protection and charging circuit. The battery arrangement must be tested for the current requirements of the Raspberry Pi, radio and other modules.

## ⚙️ Antenna Deployment Mechanism

The antenna deployment mechanism uses a nichrome wire and an IRLZ44N N-channel MOSFET.

When the deployment signal is activated, current flows through the nichrome wire and heats it. The heat breaks the securing thread, allowing the antenna to unfold.

The MOSFET acts as an electronic switch controlled by the Raspberry Pi.

## 🔌 CubeSat GPIO and Module Connections

The following connections are based on the current Raspberry Pi relay code and the project hardware configuration.

### RA-02 LoRa – SPI Bit-Bang

| RA-02 Pin | Raspberry Pi BCM GPIO |
| --------- | --------------------- |
| NSS       | GPIO5                 |
| RST       | GPIO22                |
| DIO0      | GPIO4                 |
| SCK       | GPIO18                |
| MISO      | GPIO19                |
| MOSI      | GPIO23                |

### Sensors and Other Modules

| Module      | Raspberry Pi Connection |
| ----------- | ----------------------- |
| BMP280 SDA  | I2C SDA                 |
| BMP280 SCL  | I2C SCL                 |
| MPU6050 SDA | I2C SDA                 |
| MPU6050 SCL | I2C SCL                 |
| DHT11 DATA  | GPIO24                  |
| GPS         | `/dev/serial0`          |
| DS3231      | I2C bus                 |

The BMP280 and MPU6050 share the I2C bus. The current code uses addresses `0x76` and `0x69`, respectively.

### LEDs and Deployment Control

| Component         | GPIO   |
| ----------------- | ------ |
| Red LED           | GPIO27 |
| Green LED         | GPIO25 |
| Blue LED          | GPIO16 |
| Deployment MOSFET | GPIO17 |

## 📦 CubeSat Telemetry Packet Format

The current Raspberry Pi script creates a **21-field comma-separated packet**.

```text
relay_id,unix_time,
rescue_lat,rescue_lon,emergency_type,
rescue_msg_id,rescue_millis,
bmp_temp,pressure,altitude,
dht_temp,humidity,
pi_lat,pi_lon,
accel_x,accel_y,accel_z,
gyro_x,gyro_y,gyro_z,
crc16
```

| Field            | Description                                    |
| ---------------- | ---------------------------------------------- |
| `relay_id`       | CubeSat relay packet counter                   |
| `unix_time`      | Raspberry Pi system timestamp                  |
| `rescue_lat`     | Latitude received from the Rescue Tower        |
| `rescue_lon`     | Longitude received from the Rescue Tower       |
| `emergency_type` | RESCUE, MEDICAL or LOST                        |
| `rescue_msg_id`  | Original Rescue Tower packet ID                |
| `rescue_millis`  | Rescue Tower uptime                            |
| `bmp_temp`       | BMP280 temperature                             |
| `pressure`       | Atmospheric pressure                           |
| `altitude`       | Pressure-derived atmospheric altitude estimate |
| `dht_temp`       | DHT11 temperature                              |
| `humidity`       | DHT11 relative humidity                        |
| `pi_lat`         | GPS latitude                                   |
| `pi_lon`         | GPS longitude                                  |
| `accel_x/y/z`    | MPU6050 acceleration                           |
| `gyro_x/y/z`     | MPU6050 angular velocity                       |
| `crc16`          | CRC16 calculated over the preceding fields     |

The CRC16 calculation uses the Modbus-style polynomial implementation in the Python code.

## 💻 CubeSat Source Code

**Raspberry Pi Zero W relay program:**

[Open `test_all3.py`](code/cubesat_test/test_all3.py)

The program performs the following tasks:

1. Configures the Raspberry Pi GPIO pins.
2. Initializes the BMP280 and reads its calibration data.
3. Initializes the MPU6050 and applies the configured sensor offsets.
4. Reads temperature and humidity from the DHT11.
5. Reads GPS coordinates from the serial interface.
6. Initializes the RA-02 LoRa module using SPI bit-banging.
7. Listens for incoming Rescue Tower packets.
8. Collects the sensor readings.
9. Builds a 21-field telemetry packet.
10. Calculates CRC16 and transmits the packet to the Ground Station.

---

# 🖥️ 3. Ground Station – Data Reception and Monitoring

The Ground Station is the final node of the communication network. It receives the telemetry packet transmitted by the CubeSat and forwards the information to a cloud-based dashboard.

\<p align="center">
&#x20; \<img src="[https://github.com/user-attachments/assets/1031372b-e7c2-4a83-b71b-8fddf23633d2](https://github.com/user-attachments/assets/1031372b-e7c2-4a83-b71b-8fddf23633d2)" alt="Rescue Management Dashboard" width="850"/>
\</p>

## ℹ️ Overview

| Item                  | Details                          |
| --------------------- | -------------------------------- |
| Main controller       | ESP32                            |
| Communication module  | RA-02 LoRa                       |
| Wireless connectivity | Wi-Fi                            |
| Cloud communication   | HTTPS                            |
| Data format           | Text payload                     |
| Dashboard             | Cloud-based monitoring dashboard |

## ⚙️ Working Principle

1. The ESP32 connects to the configured Wi-Fi network.
2. The RA-02 LoRa module is initialized at 433 MHz.
3. The ESP32 continuously checks for incoming LoRa packets.
4. When a packet arrives, the ESP32 reads the complete message.
5. The received message is combined with the device ID.
6. The ESP32 sends the payload to the cloud ingestion endpoint using an HTTPS POST request.
7. The cloud dashboard displays the received telemetry information.

## 🔌 ESP32 LoRa Pin Configuration

| RA-02 Pin | ESP32 GPIO |
| --------- | ---------- |
| NSS / CS  | GPIO18     |
| RST       | GPIO14     |
| DIO0      | GPIO26     |
| SCK       | GPIO5      |
| MISO      | GPIO19     |
| MOSI      | GPIO27     |
| VCC       | 3.3V       |
| GND       | GND        |

## 🌐 Cloud Communication

The ESP32 uses the following libraries:

- `SPI.h` – SPI communication
- `LoRa.h` – LoRa communication
- `WiFi.h` – Wi-Fi connectivity
- `HTTPClient.h` – HTTP requests
- `WiFiClientSecure.h` – Secure connection support

The firmware sends the received packet to a cloud endpoint using an HTTPS POST request.

The request includes:

| Header / Field  | Purpose                              |
| --------------- | ------------------------------------ |
| `Content-Type`  | Identifies the payload as plain text |
| `x-device-key`  | Authenticates the device             |
| Device ID       | Identifies the ground station        |
| Received packet | Contains the CubeSat telemetry       |

## 💻 Ground Station Source Code

**ESP32 firmware:**

[Open `groundstation4.ino`](code/ground_station/groundstation4.ino)

---

# 🔄 Complete Data Flow

\<p align="center">   \<img src="[https://github.com/user-attachments/assets/f1cdeadf-aaf6-464f-b8ff-36e7969fd3dc](https://github.com/user-attachments/assets/f1cdeadf-aaf6-464f-b8ff-36e7969fd3dc)" alt="Complete Communication Flow" width="850"/> \</p>

| Stage | Device               | Operation                                 |
| ----- | -------------------- | ----------------------------------------- |
| 1     | Rescue Tower         | Selects emergency type                    |
| 2     | Arduino Nano         | Creates the emergency packet              |
| 3     | RA-02                | Transmits the packet at 433 MHz           |
| 4     | CubeSat RA-02        | Receives the emergency packet             |
| 5     | Raspberry Pi Zero W  | Processes the incoming data               |
| 6     | Sensors              | Provide environmental and motion readings |
| 7     | Raspberry Pi Zero W  | Creates the combined 21-field packet      |
| 8     | CubeSat RA-02        | Transmits the telemetry packet            |
| 9     | Ground Station RA-02 | Receives the packet                       |
| 10    | ESP32                | Sends the data to the cloud               |
| 11    | Dashboard            | Displays the received information         |

---

# 📁 Repository Structure

The project files are organized into the following folders:

```text
Cubesat_Prototype/
│
├── code/
│   │
│   ├── rescue_tower/
│   │   └── rescue_tower.ino
│   │
│   ├── cubesat_test/
│   │   └── test_all3.py
│   │
│   └── ground_station/
│       └── groundstation4.ino
│
├── LICENSE
│
└── README.md
```

---

# 🧪 Testing and Validation

The prototype can be tested subsystem by subsystem before running the complete network.

| Subsystem       | Test                                                       |
| --------------- | ---------------------------------------------------------- |
| Rescue Tower    | Check button selection, OLED display and LoRa transmission |
| CubeSat         | Check LoRa reception and sensor readings                   |
| BMP280          | Verify temperature and pressure readings                   |
| DHT11           | Verify temperature and humidity readings                   |
| MPU6050         | Verify acceleration and gyroscope readings                 |
| GPS             | Verify valid latitude and longitude                        |
| Ground Station  | Verify LoRa packet reception                               |
| Cloud Dashboard | Verify that the received data is displayed                 |

### Suggested communication test record

| Test   | Distance | Packets sent | Packets received | Packet loss |
| ------ | -------: | -----------: | ---------------: | ----------: |
| Test 1 |     TODO |         TODO |             TODO |        TODO |
| Test 2 |     TODO |         TODO |             TODO |        TODO |
| Test 3 |     TODO |         TODO |             TODO |        TODO |

---

# ⚠️ Important Implementation Notes

- **LoRa configuration must match:** The Rescue Tower and CubeSat must use compatible frequency, spreading factor, bandwidth, coding rate and packet settings.
- **CRC configuration needs attention:** The shown Rescue Tower firmware does not enable the LoRa hardware payload CRC, while the Raspberry Pi code enables receive-side CRC checking. These settings should be made consistent before testing reception.
- **Rescue packet validation:** The current Raspberry Pi code checks that an incoming packet has six fields, but it does not verify the Rescue Tower's `msgID + millis` checksum.
- **Fallback data:** When no valid rescue packet is received in a loop, the current Pi code creates a fallback packet with zero-valued rescue fields and still transmits sensor data.
- **Altitude:** The BMP280 altitude is a pressure-based atmospheric estimate. It is not the orbital altitude of a satellite.
- **Electrical safety:** The RA-02 uses 3.3V logic. Check voltage compatibility and use appropriate level shifting wherever required.
- **Public repository security:** Do not commit Wi-Fi passwords or device API keys. Keep them in a separate private configuration file or use placeholders in public examples. If real credentials have already been published, rotate them.

---

# 🔭 Future Improvements

- Add GPS to the Rescue Tower for actual emergency location information.
- Improve packet validation and error handling.
- Use acknowledgements to confirm emergency packet reception.
- Improve antenna deployment reliability.
- Perform antenna tuning and communication range testing.
- Add solar charging and improved power management.
- Add a more detailed ground station dashboard.
- Improve the satellite's attitude monitoring and control system.
- Conduct outdoor communication and packet-loss tests.
- Design a more compact and mechanically robust CubeSat structure.

---

# ⚠️ Disclaimer

This project is an educational and experimental prototype developed to demonstrate LoRa-based emergency communication, sensor integration and satellite-relay concepts.

It is not a space-qualified CubeSat and is not certified for real emergency response. It must not be relied upon as a safety or rescue communication system.

---

# 👨‍💻 Project Repository

\<p align="center">   \<a href="[https://github.com/DonaldB2003/Cubesat_Prototype](https://github.com/DonaldB2003/Cubesat_Prototype)">     \<img src="[https://img.shields.io/badge/GitHub-View%20Project-black?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-View%20Project-black?style=for-the-badge\&logo=github)"/>   \</a> \</p>

**Repository:** [https://github.com/DonaldB2003/Cubesat_Prototype](https://github.com/DonaldB2003/Cubesat_Prototype)

