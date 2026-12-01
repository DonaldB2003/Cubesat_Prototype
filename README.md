# 🛰️ CubeSat Prototype – Rescue Communication Network

A low-cost CubeSat-based rescue communication network prototype designed using LoRa technology, Raspberry Pi, ESP32 and Arduino microcontrollers.

The project consists of three major subsystems:

- **Rescue Tower:** Generates and transmits emergency distress signals.
- **CubeSat:** Acts as an intermediate communication relay.
- **Ground Station:** Receives, processes and displays the transmitted information through a monitoring dashboard.

---

# ℹ️ Abstract

This project presents the design and development of a CubeSat-based rescue communication network integrating a rescue tower, a CubeSat relay and a ground station.

The system is designed to demonstrate how emergency information can be transmitted from a remote rescue location to a ground station using a wireless communication link.

The rescue tower generates a distress signal and transmits it using a LoRa-based communication system. The CubeSat prototype receives the transmitted signal and acts as a relay, forwarding the information to the ground station.

The ground station processes the received data and displays the rescue message on a dashboard for monitoring and response.

The project combines embedded systems, wireless communication, sensor integration, power management and antenna deployment to demonstrate the fundamental concepts involved in a satellite-assisted emergency communication system.

---

# 📒 Introduction

Communication plays a critical role during natural disasters, accidents and emergency situations. In remote areas, conventional communication infrastructure may be unavailable or damaged, making it difficult to transmit emergency information.

To address this challenge, we have developed a prototype of a satellite-assisted rescue communication network consisting of three major systems: a rescue tower, a CubeSat relay and a ground station.

### 1. Rescue Tower

The rescue tower is responsible for generating and transmitting emergency distress signals.

It uses an ESP32 microcontroller connected to a LoRa RA-02 module. The ESP32 handles the control operations, while the LoRa module provides wireless communication.

### 2. CubeSat Relay

The CubeSat acts as an intermediate communication relay between the rescue tower and the ground station.

It uses a Raspberry Pi Zero W as its On-Board Computer (OBC), along with a LoRa RA-02 communication module.

The CubeSat prototype also includes:
- Environmental and motion sensors.
- Battery and power management system.
- Antenna deployment mechanism.
- Magnetic system for attitude-control experiments.
- On-board processing and communication software.

### 3. Ground Station

The ground station is responsible for receiving and processing the information transmitted by the CubeSat.

It consists of an Arduino Nano for signal handling and decoding, along with an ESP32 for wireless connectivity and internet communication.

The processed information is transmitted to a dashboard, where incoming rescue messages can be monitored.

The complete prototype demonstrates the integration of wireless communication, embedded processing and real-time data visualization.

---

# 🛰️ What are CubeSats?

CubeSats are a class of small satellites that follow standardized dimensions and structural configurations.

A standard **1U CubeSat** has dimensions of approximately 10 × 10 × 10 cm. Larger configurations such as 1.5U, 2U, 3U, 6U and 12U are also used depending on mission requirements.

The CubeSat concept was introduced in 1999 through collaboration between California Polytechnic State University (Cal Poly) and Stanford University.

The main objective was to provide universities and research institutions with an affordable and standardized platform for developing small satellites.

Today, CubeSats are used for:
- Scientific research.
- Earth observation.
- Communication experiments.
- Technology demonstrations.
- Space environment monitoring.
- Educational and research missions.

<img width="1925" height="809" alt="CubeSat Structure" src="https://github.com/user-attachments/assets/c1b229c7-d5f7-4fd8-88fa-bec8c888d0fe" />

## Why CubeSats?

Some important advantages of CubeSats include:

- **Compact Size:** Their small dimensions make them suitable for compact satellite missions.
- **Lower Development Cost:** They are generally less expensive to develop than conventional large satellites.
- **Shorter Development Time:** Their standardized structure simplifies the development process.
- **Flexible Applications:** They can be used for communication, scientific research and Earth observation.
- **Educational Opportunities:** They provide students with practical experience in satellite technology.

## 📖 History of CubeSats

The CubeSat concept originated in the late 1990s through a collaboration between Stanford University's Space Systems Development Laboratory (SSDL) and California Polytechnic State University (Cal Poly).

Professors Bob Twiggs of Stanford University and Jordi Puig-Suari of Cal Poly proposed a standardized small-satellite platform to make access to space more affordable for universities and research institutions.

Since then, CubeSats have become an important platform for academic research, scientific missions and technology demonstrations.

---

# 🧩 Components and Structure of CubeSat

The CubeSat prototype is divided into six major layers. Each layer performs a specific function related to communication, processing, sensing, power management and antenna deployment.

<img width="1011" height="688" alt="CubeSat Architecture" src="https://github.com/user-attachments/assets/c40eb6d1-0254-4549-b1b1-67029c11f4e4" />

## Layer 1 - Antenna

Here, we have used a flexible metallic measuring tape to build the antenna. Each antenna element has an approximate length of 17.3 cm.

The antenna is larger than the CubeSat structure. Therefore, keeping it extended during storage would increase the overall dimensions of the system.

To maintain a compact configuration, we fold and wrap the antenna around the CubeSat structure. Once deployment is required, the antenna is released using the antenna deployment mechanism.

<img width="1035" height="715" alt="CubeSat Antenna" src="https://github.com/user-attachments/assets/6fafc4e4-1374-4dd9-bae1-6034a87575e3" />

## Layer 2 - Communication Radio

For wireless communication, we have used the **RA-02 LoRa module**, based on the Semtech SX1278 transceiver.

The module is designed for operation in the 433 MHz frequency variant and uses LoRa modulation, which is based on Chirp Spread Spectrum (CSS).

The RA-02 communicates with the Raspberry Pi Zero W through the SPI interface.

It is responsible for receiving and transmitting information between the CubeSat and the ground station. It is also used in the rescue tower communication system.

**Main specifications:**
- Module: RA-02
- Transceiver: Semtech SX1278
- Frequency variant: 433 MHz
- Modulation: LoRa (Chirp Spread Spectrum)
- Communication interface: SPI

**Reference:** [Semtech SX1278 Documentation](https://www.semtech.com/products/wireless-rf/lora-connect/sx1278)

<img width="600" alt="RA-02 LoRa Module" src="https://github.com/user-attachments/assets/2445d713-458b-430c-b34e-dcdbed2b15d3" />

## Layer 3 - On-Board Computer (OBC)

For the On-Board Computer, we have used the **Raspberry Pi Zero W**. It acts as the main processing unit of the CubeSat.

The Raspberry Pi is responsible for reading sensor data, processing the collected information and controlling the communication subsystem.

It communicates with the LoRa module through SPI and handles the main software operations of the CubeSat.

**Technical specifications:**
- Processor: Broadcom BCM2835
- CPU: 1 GHz single-core
- RAM: 512 MB
- Wi-Fi: 2.4 GHz 802.11 b/g/n
- Bluetooth: 4.1 and BLE
- Storage: microSD card
- GPIO: 40-pin GPIO footprint

**Official Product Page:** [Raspberry Pi Zero W](https://www.raspberrypi.com/products/raspberry-pi-zero-w/)

**Documentation:** [Raspberry Pi Zero Documentation](https://www.raspberrypi.com/documentation/computers/zero.html)

<img width="600" alt="Raspberry Pi Zero W" src="https://github.com/user-attachments/assets/884597f9-a8e2-4e25-a914-c30b1ea9f25b" />

## Layer 4 - Sensors and Attitude Monitoring

This layer consists of different sensors used to monitor the environmental conditions and movement of the CubeSat.

The collected sensor information is processed by the Raspberry Pi and can be transmitted to the ground station for monitoring and analysis.

### 1. DHT11 - Temperature and Humidity Sensor

The DHT11 is a digital sensor used to measure temperature and relative humidity.

It is connected to the Raspberry Pi through a GPIO data pin and provides digital readings of the surrounding environmental conditions.

**Applications:**
- Internal temperature monitoring.
- Humidity measurement.
- Environmental monitoring of the CubeSat prototype.

**Reference:** [DHT11 Datasheet](https://www.digikey.in/en/htmldatasheets/production/1801448/0/0/1/dht11.html)

### 2. BMP280 - Pressure and Temperature Sensor

The BMP280 is a digital barometric pressure sensor developed by Bosch Sensortec.

It measures atmospheric pressure and temperature. The sensor communicates with the Raspberry Pi through the I2C or SPI interface.

**Main features:**
- Pressure measurement range: 300–1100 hPa.
- Temperature measurement range: -40°C to +85°C.
- Communication interfaces: I2C and SPI.

**Applications:**
- Atmospheric pressure monitoring.
- Temperature measurement.
- Experimental altitude estimation under suitable atmospheric conditions.

**Reference:** [BMP280 Official Datasheet - Bosch Sensortec](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bmp280-ds001.pdf)

### 3. MPU6050 - Accelerometer and Gyroscope

The MPU6050 is a 6-axis motion sensor that combines a 3-axis accelerometer and a 3-axis gyroscope.

The accelerometer measures acceleration along the X, Y and Z axes, while the gyroscope measures angular velocity along the same three axes.

The collected data helps monitor the movement and rotational behaviour of the CubeSat.

**Applications:**
- Motion detection.
- Angular velocity measurement.
- Orientation monitoring.
- Future attitude-control experiments.

**Reference:** [MPU6050 Datasheet](https://cdn.sparkfun.com/assets/a/4/6/8/e/MPU_6050.pdf)

<img width="900" alt="CubeSat Sensors" src="https://github.com/user-attachments/assets/18ae4a67-b1fd-4ca9-b252-206e4094bce7" />

## Layer 5 - Power Management and Antenna Deployment

This layer is responsible for managing the electrical power supply and controlling the antenna deployment mechanism.

The power management system distributes the required power to the Raspberry Pi, sensors and other electronic modules.

### Antenna Deployment Mechanism

We have implemented a burn-wire-based antenna deployment mechanism using nichrome wire.

The antenna is initially folded and secured using a thread to maintain a compact structure.

When deployment is required, the nichrome wire is heated to burn the securing thread and release the antenna.

An **IRLZ44N N-channel MOSFET** is used as an electronic switch to control the current flowing through the nichrome wire.

**Working principle:**

1. The Raspberry Pi sends a control signal to the MOSFET gate through the control circuit.
2. When sufficient gate-to-source voltage is applied, the MOSFET switches ON.
3. Current flows through the nichrome wire.
4. The nichrome wire heats up and burns the securing thread.
5. The antenna is released from its folded position.

The deployment mechanism has a target operating time of approximately 3 seconds. This timing should be confirmed through repeated hardware tests.

## Layer 6 - Magnet and Battery

### Battery System

For powering the CubeSat, we have used two 3.7 V, 2600 mAh Li-ion batteries connected in parallel.

A parallel connection maintains the nominal voltage at 3.7 V while increasing the total battery capacity.

**Battery specifications:**
- Battery type: Lithium-ion.
- Number of cells: 2.
- Nominal voltage per cell: 3.7 V.
- Capacity per cell: 2600 mAh.
- Connection: Parallel (1S2P).
- Total nominal voltage: 3.7 V.
- Total capacity: 5200 mAh.
- Approximate nominal energy: 19.24 Wh.

<img width="600" alt="CubeSat Battery" src="https://github.com/user-attachments/assets/24afe857-c1c7-4c78-bb11-d20adc6877af" />

### Magnetic System

The magnetic system is intended to support attitude-control experiments.

A magnetorquer is an electromagnetic device that interacts with Earth's magnetic field to generate torque. This torque can be used to change the orientation of a satellite.

The magnetic system is intended for further development and experimentation as part of the CubeSat attitude-control subsystem.

---

# 📡 Communication Architecture

The communication subsystem establishes the data link between the rescue tower, CubeSat and ground station.

The rescue tower generates an emergency message and transmits it using the LoRa communication module.

The CubeSat receives the transmitted information and acts as an intermediate relay. It then forwards the information to the ground station, where it is processed and displayed.

<img width="1187" height="560" alt="Communication Block Diagram" src="https://github.com/user-attachments/assets/f1cdeadf-aaf6-464f-b8ff-36e7969fd3dc" />

## Communication Flow

1. The rescue tower generates a distress message.
2. The ESP32 processes the message and sends it to the LoRa RA-02 module.
3. The LoRa module transmits the message wirelessly.
4. The CubeSat receives the transmitted message through its communication module.
5. The Raspberry Pi processes the received information.
6. The CubeSat forwards the information to the ground station.
7. The ground station receives and processes the message.
8. The rescue information is displayed on the monitoring dashboard.

---

# 🚨 Rescue Management System

The Rescue Management System is designed to receive and display emergency messages transmitted through the communication network.

The ground station processes the incoming information and presents it through a dashboard interface.

This interface provides a way to monitor received rescue messages and view the information transmitted by the rescue tower through the CubeSat relay.

<img width="2138" height="1202" alt="Rescue Management System Dashboard" src="https://github.com/user-attachments/assets/1031372b-e7c2-4a83-b71b-8fddf23633d2" />

---

# ⚖️ Weight of the CubeSat

The following image shows the weight measurement of the developed CubeSat prototype.

<img width="960" height="1280" alt="CubeSat Weight Measurement" src="https://github.com/user-attachments/assets/c3968eed-e283-4b0a-828b-9d9b30b77880" />

---

# 🖥️ Ground Station

The ground station is the final stage of the rescue communication network.

It receives the information transmitted by the CubeSat, processes the received data and displays the rescue message through a dashboard.

The ground station consists of the following components:

### Arduino Nano

The Arduino Nano is used for signal handling and decoding operations within the ground station.

### ESP32

The ESP32 handles wireless connectivity and internet communication. It is used to transfer the processed information to the dashboard.

### Monitoring Dashboard

The dashboard provides a visual interface for monitoring incoming rescue messages and observing the information received from the communication network.

---

# 🔌 Hardware Pin Configuration

The following pin configurations describe the connections between the Raspberry Pi Zero W and the onboard modules.

## 1. LoRa RA-02

The RA-02 module communicates with the Raspberry Pi through the SPI interface.

| RA-02 Pin | Raspberry Pi Zero W GPIO |
|---|---|
| RST | GPIO 17 |
| CS (NSS) | GPIO 8 (CE0) |
| DIO0 | GPIO 4 |
| MOSI | GPIO 10 (SPI0 MOSI) |
| MISO | GPIO 9 (SPI0 MISO) |
| SCK | GPIO 11 (SPI0 SCLK) |
| VCC | 3.3V |
| GND | GND |

## 2. BMP280

The BMP280 is connected through the I2C interface.

| BMP280 Pin | Raspberry Pi Zero W GPIO |
|---|---|
| SDA | GPIO 2 (I2C SDA) |
| SCL | GPIO 3 (I2C SCL) |
| VCC | 3.3V |
| GND | GND |
| I2C Address | 0x76 |

## 3. MPU6050

The MPU6050 shares the I2C bus with the BMP280 and DS3231 RTC.

| MPU6050 Pin | Raspberry Pi Zero W GPIO |
|---|---|
| SDA | GPIO 2 (I2C SDA) |
| SCL | GPIO 3 (I2C SCL) |
| VCC | 3.3V |
| GND | GND |
| AD0 | HIGH |
| I2C Address | 0x69 |

> **Important:** The AD0 pin is pulled HIGH to configure the MPU6050 address as `0x69`. This avoids an address conflict with the DS3231 RTC, which uses `0x68`.
>
> The corresponding software configuration should use:
>
> `MPU6050_ADDR = 0x69`

## 4. DS3231 RTC

The DS3231 Real-Time Clock module is used to provide timekeeping information.

| DS3231 Pin | Raspberry Pi Zero W GPIO |
|---|---|
| SDA | GPIO 2 (I2C SDA) |
| SCL | GPIO 3 (I2C SCL) |
| VCC | 3.3V |
| GND | GND |
| I2C Address | 0x68 |

## 5. NEO-6M GPS Module

The NEO-6M GPS module communicates with the Raspberry Pi through the UART interface.

| NEO-6M Pin | Raspberry Pi Zero W GPIO |
|---|---|
| TX | GPIO 15 (UART RX) |
| RX | GPIO 14 (UART TX) |
| VCC | 3.3V* |
| GND | GND |

*Check the voltage requirements of your specific GPS breakout board before connecting its supply.*

## 6. DHT11 - Temperature and Humidity Sensor

The DHT11 communicates with the Raspberry Pi through a digital GPIO interface.

| DHT11 Pin | Raspberry Pi Zero W GPIO |
|---|---|
| DATA | GPIO 24 |
| VCC | 3.3V |
| GND | GND |

## 7. MOSFET - Antenna Deployment

The IRLZ44N MOSFET is used to switch the nichrome wire circuit.

| MOSFET Signal | Raspberry Pi Zero W GPIO |
|---|---|
| GATE | GPIO 18 |

The MOSFET gate should be driven through a suitable control circuit, with the nichrome current supplied by an appropriately rated power source.

## 8. Status LEDs

Three LEDs are used to indicate the operating status of the CubeSat.

| LED | GPIO | Function |
|---|---|---|
| 🔴 Red | GPIO 23 | Power ON indicator (solid) |
| 🟢 Green | GPIO 25 | Code running indicator (1 Hz blink) |
| 🔵 Blue | GPIO 16 | Data transmission indicator (blinks during TX) |

> **Note:** All status LEDs require a 330 Ω resistor connected in series.

---

# 📚 Component Datasheets and References

The following documentation can be used for understanding the components and their electrical specifications.

| Component | Datasheet / Documentation |
|---|---|
| Raspberry Pi Zero W | [Official Product Page](https://www.raspberrypi.com/products/raspberry-pi-zero-w/) |
| DHT11 | [DHT11 Datasheet](https://www.digikey.in/en/htmldatasheets/production/1801448/0/0/1/dht11.html) |
| BMP280 | [Bosch Official Datasheet](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bmp280-ds001.pdf) |
| MPU6050 | [MPU6050 Datasheet](https://cdn.sparkfun.com/assets/a/4/6/8/e/MPU_6050.pdf) |
| RA-02 / SX1278 | [Semtech SX1278 Documentation](https://www.semtech.com/products/wireless-rf/lora-connect/sx1278) |

---

# 🔭 Future Improvements

The following improvements can be considered for future development:

- Implementation of a complete magnetorquer-based attitude-control system.
- Development of an improved ground-station monitoring dashboard.
- Optimization of onboard power consumption.
- Improvement of antenna deployment reliability.
- RF link-budget analysis and antenna characterization.
- Development of a complete telemetry and command system.
- Integration of solar power generation, if required.
- Environmental testing and space-qualification studies.

---

# ⚠️ Project Disclaimer

This repository documents the design and development of an educational CubeSat and rescue communication network prototype.

The system demonstrates satellite communication concepts using prototype hardware. The use of these components does not imply that the CubeSat is space-qualified or ready for orbital deployment.

An actual space mission would require additional engineering, RF link validation, environmental testing, radiation assessment, power-system validation, regulatory approval and launch-provider requirements.

---

**Developed as a CubeSat and Rescue Communication Network Prototype at Silicon University.**
