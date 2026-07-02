# MQTT → ESP32 → STM32 Communication Pipeline

An embedded communication pipeline that receives cloud commands over MQTT, forwards them through an ESP32 gateway via UART, and executes the commands on an STM32 microcontroller.

---

## Project Objective

The objective of this project is to establish a reliable communication path between a cloud MQTT broker and an STM32 microcontroller.

The ESP32 acts as a communication gateway by:

- Connecting to a WiFi network
- Subscribing to an MQTT topic hosted on the EMQX broker
- Receiving incoming MQTT commands
- Packaging the command into a UART frame
- Forwarding the frame to the STM32

The STM32 receives the UART frame using interrupt-driven reception, validates the frame, extracts the command, and executes the requested operation.

---

# System Architecture

```
                 MQTT Publish
                 MQTTX Client
                       │
                       │
                       ▼
         EMQX Public MQTT Broker
              broker.emqx.io
                       │
                 MQTT Subscribe
                       │
                       ▼
                  ESP32 Gateway
          WiFi + MQTT + UART Framing
                       │
             UART (115200 Baud)
                       │
                       ▼
            STM32 Command Parser
                       │
             Command Execution Layer
            ┌─────────────────
            │                 │
            ▼                 ▼
         Stepper         LED Control
          Driver
```

---

# Project Structure

```
mqtt-uart-pipeline/
│
├── README.md
│
├── esp32/
│   └── main.cpp
│
├── stm32/
│   ├── main.c
│   ├── uart_parser.c
│   └── uart_parser.h
│
└── logs/
    ├── mqttx_logs.png
    ├── esp32_logs.txt
    └── stm32_logs.txt
```

---

# Software Stack

## ESP32

- Arduino Framework
- WiFi Library
- PubSubClient Library

### Responsibilities

- Connect to WiFi
- Connect to EMQX Broker
- Subscribe to MQTT Topic
- Receive MQTT Commands
- Create UART Frame
- Send Frame to STM32

---

## STM32

- STM32CubeIDE
- STM32 HAL Drivers
- UART Interrupt Reception

### Responsibilities

- Receive UART Data
- Reconstruct UART Frames
- Validate Packet
- Parse Commands
- Execute Peripheral Logic

---

# MQTT Configuration

| Parameter | Value |
|-----------|-------|
| Broker | broker.emqx.io |
| Port | 1883 |
| Topic | epicure/commands |
| QoS | 1 (PubSubClient does not support QoS 2) |

---

# UART Configuration

| Parameter | Value |
|-----------|-------|
| Baud Rate | 115200 |
| Data Bits | 8 |
| Parity | None |
| Stop Bits | 1 |
| Flow Control | None |

---

# Pin Connections

## ESP32

| Pin | Function |
|------|----------|
| GPIO17 | UART TX |
| GPIO16 | UART RX |
| GND | Common Ground |

---

## STM32

| Pin | Function |
|------|----------|
| PA3 | USART2 RX |
| PA2 | USART2 TX |
| GND | Common Ground |

---

# UART Communication Protocol

A lightweight custom UART protocol is used between the ESP32 and STM32.

## Frame Format

```
<LEN|CMD|CRC>
```

Example

```
<11|motor:200:1|B6>
```

---

## Frame Breakdown

| Field | Description |
|--------|-------------|
| `<` | Start delimiter |
| LEN | Length of the command string |
| CMD | Command payload |
| CRC | CRC-8 checksum (Polynomial 0x07) |
| `>` | End delimiter |

---

# Why Packet Framing?

UART is a continuous stream of bytes without inherent packet boundaries.

The framing protocol allows the STM32 to:

- Detect the beginning of a packet
- Detect the end of a packet
- Determine the expected payload length
- Verify packet integrity
- Reject corrupted packets

---

# CRC Validation

To improve communication reliability, every UART frame contains an 8-bit CRC.

CRC Parameters

| Parameter | Value |
|-----------|-------|
| Algorithm | CRC-8 |
| Polynomial | 0x07 |
| Initial Value | 0x00 |

The STM32 recalculates the CRC using the received command payload.

If the calculated CRC does not match the received CRC, the frame is discarded.

---

# Supported Commands

## Stepper Motor

Format

```
motor:<steps>:<direction>
```

Example

```
motor:200:1
```

Parameters

| Parameter | Description |
|-----------|-------------|
| steps | Number of motor steps |
| direction | 1 = Clockwise, 0 = Counter-Clockwise |

---

## LED

Turn ON

```
led:on
```

Turn OFF

```
led:off
```

---

# STM32 Packet Processing

Incoming UART data is processed byte-by-byte using UART interrupts.

Processing Flow

```
UART Interrupt

↓

Receive One Byte

↓

Detect '<'

↓

Store Incoming Bytes

↓

Detect '>'

↓

Extract Frame

↓

Length Validation

↓

CRC Validation

↓

Command Parsing

↓

Execute Command
```

---

# Example Communication

## MQTT Publish

```
motor:200:1
```

↓

ESP32 receives MQTT payload

↓

ESP32 creates UART frame

```
<11|motor:200:1|B6>
```

↓

STM32 receives frame

↓

STM32 validates

- Length ✓
- CRC ✓

↓

STM32 executes

```
Stepper Move

Steps = 200

Direction = Clockwise
```

---

# Error Handling

The parser performs the following validation checks before executing any command.

- Invalid frame format
- Missing delimiters
- Payload length mismatch
- CRC mismatch
- Unsupported commands
- UART buffer overflow protection

Invalid packets are discarded without affecting subsequent frames.

---

# Design Decisions

## Interrupt-Based UART

Interrupt-driven reception was selected over polling because it:

- Reduces CPU utilization
- Prevents missed bytes
- Allows asynchronous packet reception

---

## Custom UART Protocol

A lightweight framing protocol was chosen instead of JSON because:

- Smaller packet size
- Lower RAM usage
- Faster parsing
- Suitable for embedded systems

---

## ESP32 Gateway Architecture

Separating networking from application logic simplifies the STM32 firmware.

ESP32 handles:

- WiFi
- MQTT
- Internet connectivity

STM32 focuses only on:

- UART
- Parsing
- Peripheral control

This separation improves modularity and makes the system easier to maintain.

---

# Testing

The following tests were performed.

### MQTT

- Publish commands using MQTTX
- Verify subscription on ESP32

### ESP32

- Verify received MQTT payload
- Verify generated UART frame

### STM32

- Verify UART reception
- Verify frame parsing
- Verify CRC validation
- Verify command execution

> Note: `main.c` only handles HAL init and the UART RX interrupt callback.
> All framing, CRC, and command parsing live in `uart_parser.c` /
> `uart_parser.h`, which is the single source of truth for the protocol.

---

# Future Improvements

Potential enhancements include:

- CRC-16 instead of CRC-8
- ACK/NACK response mechanism
- UART receive ring buffer
- DMA-based UART reception
- Bidirectional communication
- Retry mechanism for failed packets
- Command queue for multiple requests

---

# Conclusion

This project demonstrates a modular communication pipeline between cloud infrastructure and embedded hardware using MQTT and UART.

The design emphasizes:

- Clear separation of responsibilities
- Lightweight packet framing
- Interrupt-driven UART reception
- Data integrity through CRC validation
- Simple, deterministic command parsing suitable for embedded systems

The modular structure allows the communication protocol to be extended for additional commands and peripherals with minimal changes to the existing architecture.
