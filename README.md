# 🛰️ CubeSat Prototype – Rescue Communication Network

<p align="center">
  <img src="https://github.com/user-attachments/assets/c40eb6d1-0254-4549-b1b1-67029c11f4e4" alt="CubeSat Rescue Communication Network Architecture" width="850"/>
</p>

<p align="center">
  <b>A low-cost emergency communication network using LoRa, Raspberry Pi, ESP32 and Arduino.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-CubeSat-blue?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Communication-LoRa-orange?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Controller-Raspberry%20Pi-red?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Status-Prototype-success?style=for-the-badge"/>
</p>

---

# 📖 About the Project

The **CubeSat Rescue Communication Network** is an experimental, low-cost communication prototype designed to demonstrate how emergency messages can be transmitted from an affected area to a remote monitoring station using LoRa technology.

During natural disasters such as earthquakes, floods and cyclones, conventional communication infrastructure may become damaged or unavailable. This project explores an alternative communication approach that can transmit an emergency message without depending on cellular networks for the initial communication.

The system consists of three major subsystems:

- **🗼 Rescue Tower:** Allows a person to select an emergency category and transmit a distress message using LoRa.
- **🛰️ CubeSat Relay:** Receives the emergency packet, collects environmental and motion sensor readings, and forwards the combined telemetry.
- **🖥️ Ground Station:** Receives the LoRa transmission using an ESP32 and forwards the information to a cloud-based monitoring dashboard.

The prototype combines wireless communication, embedded systems, sensor integration, data processing and cloud connectivity.

> **Project scope:** This is an educational CubeSat-inspired prototype. It is not a space-qualified satellite and has not been validated for operation in orbit.

---

# 🧩 System Flow

<p align="center">
  <img src="https://github.com/user-attachments/assets/1031372b-e7c2-4a83-b71b-8fddf23633d2" alt="Rescue Management Dashboard" width="850"/>
</p>


## How the system works

1. A person selects an emergency category using the Rescue Tower.
2. The Arduino Nano generates an emergency packet containing the message ID, timestamp, coordinates and emergency type.
3. The RA-02 LoRa module transmits the packet at 433 MHz.
4. The Raspberry Pi Zero W in the CubeSat relay receives the emergency packet.
5. The Raspberry Pi reads the connected BMP280, DHT11, MPU6050 and GPS modules.
6. The Raspberry Pi combines the emergency information with the collected sensor readings.
7. A CRC16 value is calculated and appended to the telemetry packet.
8. The CubeSat relay transmits the combined packet through LoRa.
9. The ESP32 Ground Station receives the telemetry packet.
10. The ESP32 forwards the received data to a cloud ingestion endpoint.
11. The dashboard displays the received information.

---

# 🗼 1. Rescue Tower – Emergency Signal Transmitter

The Rescue Tower is the first node in the communication network. It allows a user to select an emergency category and repeatedly transmit a short distress packet over LoRa at 433 MHz.

<img width="223" height="297" alt="image" src="https://github.com/user-attachments/assets/4da7e787-45e0-435b-a44c-273c895c3a12" />

## ℹ️ Overview

| Item | Details |
|---|---|
| Role | Generates and transmits emergency distress packets |
| Controller | Arduino Nano |
| Radio | RA-02 LoRa module (SX1278), 433 MHz |
| Display | 0.96-inch SSD1306 OLED, I2C |
| Input | Push button |
| Indicators | Red LED and green LED |
| Antenna | V-dipole, approximately 2 × 17.3 cm |
| Emergency types | `RESCUE`, `MEDICAL`, `LOST` |
| Transmission interval | Approximately one packet per second while sending |

## 🧩 Components

| Component | Purpose |
|---|---|
| Arduino Nano | Main controller |
| RA-02 LoRa module | Wireless emergency transmission |
| SSD1306 OLED | Displays emergency type and system status |
| Push button | Selects emergency type and starts/stops transmission |
| Red LED | Power indicator |
| Green LED | Transmission indicator |
| V-dipole antenna | 433 MHz radio transmission |

## 🔌 Hardware Pin Configuration

### LoRa RA-02

| RA-02 Pin | Arduino Nano Pin |
|---|---|
| NSS | D10 |
| RST | D9 |
| DIO0 | D2 |
| MOSI | D11 |
| MISO | D12 |
| SCK | D13 |
| VCC | 3.3V |
| GND | GND |

> **Important electrical consideration:** The RA-02 is a 3.3V module. The Arduino Nano normally operates with 5V logic. Use suitable level shifting on the Nano-to-RA-02 signal lines, including NSS, MOSI, SCK and RST. Do not apply 5V directly to the RA-02 input pins. Also ensure that the 3.3V supply can handle the radio's transmit-current requirements.

### OLED, Button and LEDs

| Component | Arduino Nano Pin |
|---|---|
| OLED SDA | A4 |
| OLED SCL | A5 |
| Push button | D5 |
| Green LED | D3 |
| Red LED | D4 |

## ⚙️ Working Principle

| Button action | Function |
|---|---|
| Short press (under 0.7 seconds) | Cycles through RESCUE, MEDICAL and LOST |
| Long press (0.7 seconds or more) | Starts or stops transmission |

The OLED displays the selected emergency category and the current operating state.

While transmission is active:

- The green LED blinks during packet transmission.
- The red LED remains on as the power indicator.
- The tower transmits approximately one packet per second.

## 📦 Rescue Tower Packet Format

The Rescue Tower generates a six-field comma-separated packet.

```text
msgID,millis,lat,lon,type,checksum
```

Example:

```text
1,1002,22.57,88.36,RESCUE,1003
```

| Field | Description |
|---|---|
| `msgID` | Emergency message counter |
| `millis` | Time since the Arduino was powered on |
| `lat` | Fixed latitude value in the firmware |
| `lon` | Fixed longitude value in the firmware |
| `type` | Emergency category: RESCUE, MEDICAL or LOST |
| `checksum` | Simple checksum calculated as `msgID + millis` |

**Location limitation:** The current Rescue Tower firmware uses fixed coordinates. It does not have an onboard GPS receiver, so the transmitted coordinates do not represent the user's live location.

**Checksum limitation:** The checksum is a simple arithmetic value, not a cryptographic authentication mechanism or a CRC.

## 📡 LoRa Configuration

| Parameter | Value |
|---|---|
| Frequency | 433 MHz |
| Spreading factor | SF7 |
| Bandwidth | 125 kHz |
| Coding rate | 4/5 |
| Hardware payload CRC | Disabled in the shown Rescue Tower firmware |

The receiving CubeSat must use compatible LoRa settings. The hardware CRC configuration must also be made consistent between the transmitter and receiver.

## 💻 Source Code

**Arduino Nano firmware:**

[Open Rescue Tower Code](code/rescue_tower/rescue_tower.ino)

Libraries used:

- LoRa by Sandeep Mistry
- Adafruit GFX Library
- Adafruit SSD1306

---

# 🛰️ 2. CubeSat Relay – On-board Processing Unit

The CubeSat Relay acts as an intermediate communication node between the Rescue Tower and the Ground Station.

It receives the emergency packet through the RA-02 LoRa module. The Raspberry Pi Zero W processes the received information, collects sensor readings and prepares a combined telemetry packet for transmission to the Ground Station.

<p align="center">
  <img src="https://github.com/user-attachments/assets/f1cdeadf-aaf6-464f-b8ff-36e7969fd3dc" alt="Communication System Block Diagram" width="850"/>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/c1b229c7-d5f7-4fd8-88fa-bec8c888d0fe" alt="CubeSat Structure" width="550"/>
</p>

## ℹ️ Overview

| Item | Details |
|---|---|
| Main controller | Raspberry Pi Zero W |
| Communication module | RA-02 LoRa (SX1278) |
| Communication frequency | 433 MHz |
| Environmental sensors | BMP280 and DHT11 |
| Motion sensor | MPU6050 |
| Positioning module | NEO-6M GPS |
| Real-time clock module | DS3231 |
| Power source | 2 × 3.7V, 2600mAh Li-ion cells in parallel |
| Antenna | Deployable measuring-tape antenna |

## 🧠 On-board Computer – Raspberry Pi Zero W

<p align="center">
  <img src="https://github.com/user-attachments/assets/884597f9-a8e2-4e25-a914-c30b1ea9f25b" alt="Raspberry Pi Zero W" width="420"/>
</p>

The Raspberry Pi Zero W acts as the main processing unit of the CubeSat prototype.

It is responsible for:

- Controlling the LoRa communication module.
- Collecting data from the connected sensors.
- Reading GPS coordinates.
- Processing incoming emergency packets.
- Creating the combined telemetry packet.
- Transmitting the processed information to the Ground Station.

| Specification | Details |
|---|---|
| Processor | Broadcom BCM2835 |
| CPU | 1 GHz single-core |
| RAM | 512 MB |
| Wireless | 2.4 GHz Wi-Fi 802.11 b/g/n |
| Bluetooth | Bluetooth 4.1 and BLE |
| Storage | microSD card |
| GPIO | 40-pin GPIO header |

Official product page: [Raspberry Pi Zero W](https://www.raspberrypi.com/products/raspberry-pi-zero-w/)

## 📡 LoRa Communication Module – RA-02

<p align="center">
  <img src="https://github.com/user-attachments/assets/2445d713-458b-430c-b34e-dcdbed2b15d3" alt="RA-02 LoRa Module" width="350"/>
</p>

The RA-02 module is based on the Semtech SX1278 LoRa transceiver. It provides long-range, low-data-rate wireless communication between the Rescue Tower, CubeSat Relay and Ground Station.

The Raspberry Pi communicates with the module through SPI. In the current Python implementation, SPI communication is performed using GPIO bit-banging.

| Parameter | Details |
|---|---|
| Module | RA-02 |
| Transceiver | SX1278 |
| Frequency variant | 433 MHz |
| Communication | LoRa |
| Interface | SPI |
| Supply voltage | 3.3V |

## 🧭 Antenna System

<p align="center">
  <img src="https://github.com/user-attachments/assets/6fafc4e4-1374-4dd9-bae1-6034a87575e3" alt="CubeSat Measuring Tape Antenna" width="450"/>
</p>

A flexible metallic measuring tape is used to construct the antenna elements.

Each element is approximately 17.3 cm long. This is close to a quarter wavelength at 433 MHz.

The antenna is wrapped around the CubeSat structure to keep the prototype compact during storage.

A nichrome-wire deployment mechanism is used to release the antenna. When activated, the nichrome wire heats the securing thread, allowing the antenna elements to unfold.

> The antenna dimensions are initial design estimates. Actual antenna performance depends on the antenna geometry, feed arrangement, ground structure and surrounding materials. RF testing and tuning are required before claiming proper impedance matching or transmission efficiency.

## 🌡️ Sensors and Attitude Monitoring

The CubeSat uses multiple sensors to collect environmental, positional and motion-related information.

<p align="center">
  <img src="https://github.com/user-attachments/assets/18ae4a67-b1fd-4ca9-b252-206e4094bce7" alt="CubeSat Sensor Modules" width="650"/>
</p>

### 1. BMP280 – Pressure and Temperature Sensor

The BMP280 measures atmospheric pressure and temperature.

| Parameter | Details |
|---|---|
| Measurements | Temperature and pressure |
| Interface | I2C |
| I2C address | `0x76` |
| Connection | SDA and SCL |

The Raspberry Pi uses the pressure measurement to calculate an approximate atmospheric altitude.

This altitude is a pressure-derived estimate and is not the orbital altitude of a satellite.

### 2. DHT11 – Temperature and Humidity Sensor

The DHT11 measures the surrounding temperature and relative humidity.

| Parameter | Details |
|---|---|
| Measurements | Temperature and relative humidity |
| Interface | Digital |
| GPIO pin | BCM GPIO24 |

The sensor readings are included in the outgoing telemetry packet.

### 3. MPU6050 – Accelerometer and Gyroscope

The MPU6050 is used to monitor the movement and angular motion of the CubeSat prototype.

It contains:

- A three-axis accelerometer.
- A three-axis gyroscope.

| Measurement | Axis |
|---|---|
| Acceleration | X, Y and Z |
| Angular velocity | X, Y and Z |
| Interface | I2C |
| I2C address used | `0x69` |

The accelerometer readings are expressed in `g`, while the gyroscope readings are expressed in degrees per second.

The current Python code applies configured calibration offsets to the sensor readings.

### 4. NEO-6M GPS Module

The GPS module provides geographical position coordinates.

| Parameter | Details |
|---|---|
| Module | NEO-6M |
| Interface | UART |
| Serial device | `/dev/serial0` |
| Baud rate | 9600 |
| Output | Latitude and longitude |

The current Raspberry Pi code reads NMEA GPS sentences and extracts coordinates from GPGGA/GNGGA messages.

If a valid GPS position is unavailable, the script uses `0,0` as the fallback coordinates.

### 5. DS3231 – Real-Time Clock

The DS3231 is included in the hardware design as a real-time clock module.

| Parameter | Details |
|---|---|
| Module | DS3231 |
| Interface | I2C |
| I2C address | `0x68` |

**Current implementation note:** The current `test_all3.py` script uses the Raspberry Pi system time to generate the Unix timestamp. It does not currently read the DS3231.

## 🔋 Power Management

<p align="center">
  <img src="https://github.com/user-attachments/assets/24afe857-c1c7-4c78-bb11-d20adc6877af" alt="CubeSat Battery Arrangement" width="450"/>
</p>

The prototype uses two 3.7V, 2600mAh Li-ion cells connected in parallel.

| Parameter | Value |
|---|---|
| Cell voltage | 3.7V nominal |
| Capacity per cell | 2600mAh |
| Cell arrangement | Parallel (1S2P) |
| Total nominal capacity | 5200mAh |
| Nominal energy | Approximately 19.24Wh |

The parallel arrangement increases the available capacity while maintaining a nominal voltage of 3.7V.

The battery system requires:

- Matched cells with similar voltage and condition.
- A suitable protection circuit.
- A compatible charging circuit.
- Proper voltage regulation for the Raspberry Pi and peripheral modules.
- Adequate current capacity for the radio transmission and deployment mechanism.

> Never connect unprotected Li-ion cells directly to the electronics without suitable battery protection and power regulation.

## ⚙️ Antenna Deployment Mechanism

The antenna deployment mechanism uses a nichrome wire and an IRLZ44N N-channel MOSFET.

The basic operating principle is:

1. The Raspberry Pi provides a deployment control signal.
2. The MOSFET acts as an electronic switch.
3. Current flows through the nichrome wire.
4. The wire heats up and breaks the securing thread.
5. The antenna is released and unfolds.

The current Python script declares the deployment MOSFET GPIO, but the deployment sequence is not implemented in the shown code. The mechanism therefore requires separate control logic and hardware validation.

The nichrome circuit should use a suitable power source, current limiting/design calculations and safe switching arrangements. The MOSFET gate drive and thermal limits must also be checked.

## 🔌 CubeSat GPIO and Module Connections

The following connections are based on the current Raspberry Pi relay code and the hardware configuration.

### RA-02 LoRa – SPI Bit-Bang

| RA-02 Pin | Raspberry Pi BCM GPIO |
|---|---|
| NSS | GPIO5 |
| RST | GPIO22 |
| DIO0 | GPIO4 |
| SCK | GPIO18 |
| MISO | GPIO19 |
| MOSI | GPIO23 |

### Sensors and Other Modules

| Module | Raspberry Pi Connection |
|---|---|
| BMP280 SDA | I2C SDA |
| BMP280 SCL | I2C SCL |
| MPU6050 SDA | I2C SDA |
| MPU6050 SCL | I2C SCL |
| DHT11 DATA | GPIO24 |
| GPS | `/dev/serial0` |
| DS3231 | I2C bus |

The BMP280 and MPU6050 share the I2C bus. Their addresses in the current configuration are `0x76` and `0x69`, respectively.

The DS3231 uses address `0x68`.

### LEDs and Deployment Control

| Component | GPIO |
|---|---|
| Red LED | GPIO27 |
| Green LED | GPIO25 |
| Blue LED | GPIO16 |
| Deployment MOSFET | GPIO17 |

The deployment MOSFET GPIO is declared in the current code, but its actual switching operation is not yet implemented.

## 📦 CubeSat Telemetry Packet Format

The current Raspberry Pi script generates a **21-field comma-separated telemetry packet**.

```text
relay_id,unix_time,rescue_lat,rescue_lon,emergency_type,
rescue_msg_id,rescue_millis,bmp_temp,pressure,altitude,
dht_temp,humidity,pi_lat,pi_lon,accel_x,accel_y,accel_z,
gyro_x,gyro_y,gyro_z,crc16
```

| Field | Description |
|---|---|
| `relay_id` | CubeSat relay packet counter |
| `unix_time` | Raspberry Pi system timestamp |
| `rescue_lat` | Latitude received from the Rescue Tower |
| `rescue_lon` | Longitude received from the Rescue Tower |
| `emergency_type` | RESCUE, MEDICAL or LOST |
| `rescue_msg_id` | Original Rescue Tower packet ID |
| `rescue_millis` | Rescue Tower uptime |
| `bmp_temp` | BMP280 temperature |
| `pressure` | Atmospheric pressure |
| `altitude` | Pressure-derived atmospheric altitude estimate |
| `dht_temp` | DHT11 temperature |
| `humidity` | DHT11 relative humidity |
| `pi_lat` | GPS latitude |
| `pi_lon` | GPS longitude |
| `accel_x` | MPU6050 X-axis acceleration |
| `accel_y` | MPU6050 Y-axis acceleration |
| `accel_z` | MPU6050 Z-axis acceleration |
| `gyro_x` | MPU6050 X-axis angular velocity |
| `gyro_y` | MPU6050 Y-axis angular velocity |
| `gyro_z` | MPU6050 Z-axis angular velocity |
| `crc16` | CRC16 calculated over the preceding 20 fields |

The CRC16 calculation uses the Modbus-style reflected polynomial `0xA001` with an initial value of `0xFFFF`, as implemented in the Python script.

The CRC16 is calculated over the comma-separated payload fields before the CRC value is appended.

**Important:** The current CubeSat code checks that the incoming Rescue Tower packet contains six fields, but it does not verify the Rescue Tower's arithmetic checksum. The outgoing CRC16 therefore protects the generated telemetry packet only to the extent that the receiving system actually checks it; the current Ground Station firmware forwards the raw packet without validating it.

## 💻 CubeSat Source Code

**Raspberry Pi Zero W relay program:**

[Open `test_all3.py`](cubesat_test/test_all3.py)

The program performs the following tasks:

1. Configures the Raspberry Pi GPIO pins.
2. Initializes the BMP280 and reads its calibration data.
3. Initializes the MPU6050 and applies the configured sensor offsets.
4. Reads temperature and humidity from the DHT11.
5. Reads GPS coordinates through the serial interface.
6. Initializes the RA-02 LoRa module using SPI bit-banging.
7. Listens for incoming Rescue Tower packets.
8. Reads the connected sensor values.
9. Creates a 21-field telemetry packet.
10. Calculates CRC16 and transmits the packet to the Ground Station.

**Transmission behaviour:** The current script sends telemetry approximately every two seconds. If no new Rescue Tower packet is received, it uses fallback rescue information such as zero coordinates and `NONE` for the emergency type. Therefore, a transmitted telemetry packet does not necessarily mean that a new emergency message has been received.

---

# 🖥️ 3. Ground Station – Data Reception and Monitoring

The Ground Station is the final node of the communication network. It receives the telemetry packet transmitted by the CubeSat Relay and forwards the received information to a cloud-based dashboard.

<p align="center">
  <img src="https://github.com/user-attachments/assets/1031372b-e7c2-4a83-b71b-8fddf23633d2" alt="Rescue Management Dashboard" width="850"/>
</p>

## ℹ️ Overview

| Item | Details |
|---|---|
| Main controller | ESP32 |
| Communication module | RA-02 LoRa |
| Wireless connectivity | Wi-Fi |
| Cloud communication | HTTPS |
| Data format | Raw text payload |
| Dashboard | Cloud-based monitoring dashboard |

## ⚙️ Working Principle

1. The ESP32 connects to the configured Wi-Fi network.
2. The RA-02 LoRa module is initialized at 433 MHz.
3. The ESP32 continuously checks for incoming LoRa packets.
4. When a packet arrives, the ESP32 reads the complete message.
5. The received message is combined with the Ground Station device ID.
6. The ESP32 sends the payload to the cloud ingestion endpoint using an HTTPS POST request.
7. The cloud dashboard receives and displays the forwarded information.

**Current implementation note:** The ESP32 firmware forwards the received LoRa payload as raw text. It does not currently decode or validate each of the 21 telemetry fields before forwarding the packet.

## 🔌 ESP32 LoRa Pin Configuration

| RA-02 Pin | ESP32 GPIO |
|---|---|
| NSS / CS | GPIO18 |
| RST | GPIO14 |
| DIO0 | GPIO26 |
| SCK | GPIO5 |
| MISO | GPIO19 |
| MOSI | GPIO27 |
| VCC | 3.3V |
| GND | GND |

> The ESP32 and RA-02 must share a common ground. Use a stable 3.3V supply capable of handling the radio's current requirements.

## 🌐 Cloud Communication

The ESP32 firmware uses the following libraries:

- `SPI.h` – SPI communication.
- `LoRa.h` – LoRa communication.
- `WiFi.h` – Wi-Fi connectivity.
- `HTTPClient.h` – HTTP requests.
- `WiFiClientSecure.h` – HTTPS connection support.

The firmware forwards the received LoRa packet to a cloud ingestion endpoint using an HTTPS POST request.

The request includes:

| Header / Field | Purpose |
|---|---|
| `Content-Type` | Identifies the payload as plain text |
| `x-device-key` | Authenticates the device |
| Device ID | Identifies the Ground Station |
| Received packet | Contains the CubeSat telemetry |

### Security considerations

The firmware should not contain publicly exposed Wi-Fi passwords or device API keys.

Store credentials in a separate configuration file that is excluded from Git, or use an appropriate secure provisioning method.

The current development code uses `client.setInsecure()`, which disables TLS certificate verification. This should be replaced with proper certificate validation before production use.

## 💻 Ground Station Source Code

**ESP32 firmware:**

[Open `groundstation4.ino`](code/ground_station/groundstation4.ino)

---

# 🔄 Complete Data Flow

<p align="center">
  <img src="https://github.com/user-attachments/assets/f1cdeadf-aaf6-464f-b8ff-36e7969fd3dc" alt="Complete Communication Flow" width="850"/>
</p>

| Stage | Device | Operation |
|---|---|---|
| 1 | Rescue Tower | Selects emergency category |
| 2 | Arduino Nano | Generates the emergency packet |
| 3 | RA-02 | Transmits the packet at 433 MHz |
| 4 | CubeSat RA-02 | Receives the emergency packet |
| 5 | Raspberry Pi Zero W | Processes the incoming information |
| 6 | Sensors | Provide environmental and motion readings |
| 7 | Raspberry Pi Zero W | Creates the combined 21-field packet |
| 8 | CubeSat RA-02 | Transmits the telemetry packet |
| 9 | Ground Station RA-02 | Receives the telemetry packet |
| 10 | ESP32 | Forwards the raw packet to the cloud |
| 11 | Cloud Dashboard | Displays the received information |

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
│   └── ground_station/
│       └── groundstation4.ino
│
├── cubesat_test/
│   └── test_all3.py
│
├── LICENSE
│
└── README.md
```

---

# 🧪 Testing and Validation

The prototype should be tested subsystem by subsystem before operating the complete communication network.

| Subsystem | Test |
|---|---|
| Rescue Tower | Check button selection, OLED display and LoRa transmission |
| CubeSat Relay | Check LoRa reception and telemetry transmission |
| BMP280 | Verify temperature and pressure readings |
| DHT11 | Verify temperature and humidity readings |
| MPU6050 | Verify acceleration and gyroscope readings |
| GPS | Verify valid latitude and longitude |
| Ground Station | Verify LoRa packet reception |
| Cloud Dashboard | Verify that the forwarded data is displayed |
| Antenna | Verify deployment and RF performance |
| Power System | Verify voltage stability and current requirements |

### Suggested communication test record

| Test | Distance | Packets sent | Packets received | Packet loss |
|---|---:|---:|---:|---:|
| Test 1 | TODO | TODO | TODO | TODO |
| Test 2 | TODO | TODO | TODO | TODO |
| Test 3 | TODO | TODO | TODO | TODO |

Packet loss can be calculated using:

```text
Packet Loss (%) =
((Packets Sent - Packets Received) / Packets Sent) × 100
```

Record the antenna arrangement, transmission settings, test environment and distance for each experiment to make the results reproducible.

---

# ⚠️ Important Implementation Notes

- **LoRa configuration:** The Rescue Tower, CubeSat Relay and Ground Station must use compatible frequency, spreading factor, bandwidth, coding rate and packet settings.
- **Hardware CRC:** The shown Rescue Tower firmware does not enable LoRa hardware payload CRC, whereas the Raspberry Pi receiver enables receive-side CRC checking. Make these settings consistent before testing.
- **Software checksum:** The Rescue Tower generates a checksum using `msgID + millis`. The current Raspberry Pi code checks the six-field packet structure but does not verify this checksum.
- **Telemetry CRC16:** The CubeSat calculates CRC16 for its outgoing telemetry packet. The current ESP32 Ground Station firmware forwards the raw payload and does not independently validate this CRC16.
- **Fallback data:** When no new rescue packet is received, the current Raspberry Pi script can still transmit sensor telemetry using fallback rescue fields.
- **GPS limitations:** The Rescue Tower uses fixed coordinates. The NEO-6M provides the Raspberry Pi's GPS coordinates, not the actual location of the person requesting help.
- **Altitude:** The BMP280 provides a pressure-derived atmospheric altitude estimate. It cannot measure the orbital altitude of a satellite.
- **DS3231:** The RTC is present in the hardware configuration but is not currently read by the Raspberry Pi script.
- **Deployment mechanism:** The MOSFET GPIO is declared in the current script, but the antenna deployment sequence is not yet implemented.
- **Electrical safety:** The RA-02 operates at 3.3V. Check supply current, logic levels, grounding and voltage compatibility.
- **Public repository security:** Never publish Wi-Fi passwords, API keys or other credentials. If actual credentials have already been committed, rotate them and remove them from the Git history as appropriate.
- **Regulatory compliance:** Verify applicable radio-frequency regulations and permissions before conducting over-the-air transmission. A 433 MHz module does not automatically authorize unrestricted transmission.

---

# 🔭 Future Improvements

- Add a GPS module to the Rescue Tower to obtain actual emergency location information.
- Implement proper validation of the Rescue Tower checksum.
- Add acknowledgements to confirm emergency packet reception.
- Add unique message IDs and duplicate-packet handling.
- Implement telemetry CRC16 verification at the Ground Station.
- Improve the antenna deployment mechanism and add deployment feedback.
- Perform antenna tuning and communication range testing.
- Implement proper battery monitoring and power management.
- Add solar charging as a future power source.
- Integrate the DS3231 into the Raspberry Pi software.
- Add a more detailed ground station dashboard.
- Improve attitude monitoring and explore attitude-control experiments.
- Conduct outdoor communication and packet-loss tests.
- Design a more compact and mechanically robust CubeSat structure.
- Investigate space-environment compatibility and qualification for any future flight-oriented version.

---

# ⚠️ Disclaimer

This project is an educational and experimental prototype developed to demonstrate LoRa-based emergency communication, sensor integration, embedded processing and CubeSat-inspired relay concepts.

It is not a space-qualified CubeSat and is not certified for real emergency response. It must not be relied upon as a safety or rescue communication system.

---

# 👨‍💻 Project Repository

<p align="center">
  <a href="https://github.com/DonaldB2003/Cubesat_Prototype">
    <img src="https://img.shields.io/badge/GitHub-View%20Project-black?style=for-the-badge&logo=github"/>
  </a>
</p>

**Repository:** [DonaldB2003/Cubesat_Prototype](https://github.com/DonaldB2003/Cubesat_Prototype)

