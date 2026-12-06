# Smart Automation – Arduino UNO Based Relay Control System

## 1. Project Overview

Smart Automation is a basic embedded systems project that demonstrates the automatic control of an electrical load using an Arduino UNO and a relay module.

The system uses an Arduino UNO as the main controller and a relay module as an electronic switching interface to control a low-voltage DC bulb.

The Arduino is programmed to switch the bulb ON and OFF automatically at predefined time intervals. This project introduces the fundamentals of automation, relay interfacing, microcontroller programming, and electrical safety.

## 2. Objectives

- Understand the fundamentals of smart automation.
- Interface a relay module with Arduino UNO.
- Control a low-voltage DC bulb automatically.
- Understand relay switching operations.
- Learn NO, NC, and COM relay terminals.
- Develop basic embedded C/C++ programming skills.
- Understand electrical safety precautions.

## 3. Components Required

| S.No | Component | Quantity |
|---|---|---|
| 1 | Arduino UNO | 1 |
| 2 | 5V Relay Module | 1 |
| 3 | Low-Voltage DC Bulb | 1 |
| 4 | External DC Power Supply | 1 |
| 5 | Jumper Wires | As required |
| 6 | Breadboard (if required) | 1 |

## 4. Software Requirements

- Arduino IDE
- Tinkercad Circuits
- Embedded C/C++ programming

## 5. System Architecture

The project consists of three main sections:

**Input Section:**
- Arduino receives and processes the programmed instructions.

**Control Section:**
- Arduino UNO controls the relay module through a digital output pin.

**Output Section:**
- The relay switches the external low-voltage DC supply to control the bulb.

## 6. Circuit Connections

### Arduino UNO to Relay Module

| Arduino UNO | Relay Module |
|---|---|
| 5V | VCC |
| GND | GND |
| Digital Pin 7 | IN |

### Relay Module to DC Bulb

| Relay Terminal | Connection |
|---|---|
| COM | External DC supply positive (+) |
| NO | Bulb positive (+) |
| Bulb negative (−) | External DC supply negative (−) |

The Normally Open (NO) terminal is used so that the bulb remains OFF when the relay is inactive.

**Note:** Use a DC bulb and power supply with compatible voltage and current ratings.

## 7. Arduino Program

The following program automatically switches the bulb ON for 5 seconds and OFF for 5 seconds.

```cpp
// Smart Automation Using Arduino UNO and Relay

const int relayPin = 7;

void setup() {

  // Configure relay pin as output
  pinMode(relayPin, OUTPUT);

  // Initially turn relay OFF
  digitalWrite(relayPin, HIGH);
}

void loop() {

  // Turn ON the relay and bulb
  digitalWrite(relayPin, LOW);

  delay(5000);

  // Turn OFF the relay and bulb
  digitalWrite(relayPin, HIGH);

  delay(5000);
}
```

**Note:** This code assumes an active-LOW relay module. For an active-HIGH module, reverse the HIGH and LOW commands.

## 8. Working Principle

The Smart Automation system operates based on programmed switching instructions.

1. Arduino UNO starts executing the program.
2. The Arduino sends a control signal to the relay module through digital pin D7.
3. The relay activates and connects COM with NO.
4. The external DC supply powers the bulb.
5. The bulb turns ON for 5 seconds.
6. Arduino deactivates the relay.
7. The bulb turns OFF for 5 seconds.
8. The process repeats continuously.

## 9. Expected Output

| Time Interval | Relay Status | Bulb Status |
|---|---|---|
| 0–5 seconds | ON | ON |
| 5–10 seconds | OFF | OFF |
| 10–15 seconds | ON | ON |
| 15–20 seconds | OFF | OFF |

The bulb automatically switches ON and OFF according to the programmed timing.

## 10. Testing Procedure

1. Open Arduino IDE or Tinkercad Circuits.
2. Place the Arduino UNO and relay module.
3. Connect Arduino 5V to relay VCC.
4. Connect Arduino GND to relay GND.
5. Connect Arduino digital pin D7 to relay IN.
6. Connect the low-voltage DC bulb through the relay COM and NO terminals.
7. Connect the external DC supply with correct polarity.
8. Upload the Arduino program.
9. Start the simulation or power the circuit.
10. Observe the automatic ON/OFF operation of the bulb.

## 11. Safety Precautions

Electrical safety is an important part of automation projects.

- Use only low-voltage DC power for this practical implementation.
- Check the relay module's voltage and current ratings.
- Disconnect the power supply before changing connections.
- Avoid loose wires and exposed conductors.
- Never experiment with household AC mains electricity.
- Household mains wiring must be performed by a qualified electrician.

Mains electricity can cause severe electric shocks, burns, and electrical fires. Proper insulation, earthing, and protective devices are essential.

## 12. Applications

- Automatic lighting systems.
- Basic home automation.
- DC load switching.
- Embedded control systems.
- Industrial automation fundamentals.
- Smart electrical control systems.

## 13. Result

Successfully designed and implemented a Smart Automation system using Arduino UNO and a relay module to automatically control a low-voltage DC bulb.

The system demonstrated automatic load switching based on predefined programming instructions.

## 14. Conclusion

This project provided practical knowledge of Arduino-based automation, relay interfacing, DC load control, and embedded C/C++ programming.

It helped develop an understanding of how microcontrollers can automate electrical devices through relay switching mechanisms.

This implementation serves as a foundation for developing more advanced home automation and IoT-based control systems.

## 15. Future Enhancements

- Add a push button for manual control.
- Integrate an IR or motion sensor for automatic lighting.
- Add an LDR for light-dependent switching.
- Implement Wi-Fi-based remote control using ESP32.
- Develop a mobile application for monitoring and controlling loads.

---

**Project Name:** Smart Automation

**Project Category:** Embedded Systems and Automation

**Microcontroller:** Arduino UNO

**Programming Language:** Embedded C/C++

**Switching Device:** 5V Relay Module

**Output Device:** Low-Voltage DC Bulb

**Simulation Platform:** Tinkercad Circuits
