# Activity 6 – ESP32 MQTT with HiveMQ Cloud and Express.js

**NodeMCU IoT: Connecting the ESP32 and an Express Server through MQTT (HiveMQ Cloud), Local and Online**

## Project Overview

This project demonstrates communication between an ESP32 microcontroller and an Express.js server using the MQTT protocol through HiveMQ Cloud.

Unlike direct HTTP communication, MQTT uses a publish/subscribe messaging model, allowing the ESP32 and Express server to communicate through a cloud-based broker.

The project includes local server operation and online deployment using Vercel.

**Project Status:** Work in Progress (WIP)

## Technologies Used

- ESP32
- Arduino IDE
- C++
- MQTT Protocol
- HiveMQ Cloud
- Node.js
- Express.js
- MQTT.js
- Postman
- Vercel

## System Architecture

The ESP32 and Express.js server connect independently to HiveMQ Cloud.

- **ESP32:** Publishes sensor readings and receives LED commands.
- **HiveMQ Cloud:** Acts as the MQTT message broker.
- **Express.js Server:** Subscribes to sensor readings and publishes commands.
- **Postman:** Tests the Express API endpoints.
- **Vercel:** Hosts the online Express API.

## MQTT Topics

| Topic | Description |
|---|---|
| `/readings` | ESP32 publishes sensor readings |
| `/status` | Reports device online/offline status |
| `/led` | Receives LED ON/OFF commands |

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/readings` | Get reading history |
| GET | `/api/readings/latest` | Get latest reading |
| GET | `/api/status` | Check ESP32 status |
| POST | `/api/led` | Control ESP32 LED |

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/activity-6-esp32-mqtt.git
cd activity-6-esp32-mqtt
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file and configure your HiveMQ credentials.

```env
MQTT_HOST=your-hivemq-host
MQTT_PORT=8883
MQTT_USERNAME=your-username
MQTT_PASSWORD=your-password
TOPIC_BASE=pup/cpe/group01
```

Never upload your actual `.env` file or credentials to GitHub.

### 4. Run the Express Server

```bash
node server.js
```

### 5. Test the API

Use Postman to test the API endpoints locally.

```text
http://localhost:3000
```

## Project Development

This repository is currently under development. Source code, implementation updates, testing results, and additional features will be added as the laboratory activity progresses.

## Learning Objectives

- Understand MQTT publish/subscribe communication.
- Configure HiveMQ Cloud.
- Connect ESP32 to an MQTT broker.
- Develop an Express.js MQTT server.
- Implement HTTP API endpoints for device monitoring and control.
- Deploy an Express server to Vercel.

Not yet finish, to be continue

Instructor: ____________________

## License

This project is intended for educational and academic purposes.
