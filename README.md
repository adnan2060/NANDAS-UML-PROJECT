# Voice-Controlled Smart Home Hub - UML Simulation Project

## Project Overview

This project is a **UML mini-project** that demonstrates the design and working behavior of a voice-controlled smart home hub. Instead of connecting the system to real Internet of Things (IoT) hardware, it uses a web-based simulation to represent smart devices, sensors, voice commands, security events, and automation scenes.

The simulation makes the project easier to understand, demonstrate, and test while still showing how the major components of a smart home system interact. It focuses on software behavior, system flow, and UML concepts rather than physical wiring or installed hardware.

## Purpose of the Simulation

In a real IoT implementation, devices would communicate through sensors, controllers, microcontrollers, Wi-Fi modules, and cloud or local services. Building that full environment requires additional hardware, networks, and integration work.

This project was created to **simulate those IoT operations in software**. Buttons, voice input, text commands, device states, power calculations, temperature values, and security alerts model the actions that real smart-home components would perform.

The simulation is especially useful for:

- Demonstrating UML use-case and interaction scenarios
- Testing voice-command logic without physical devices
- Visualizing smart-home automation workflows
- Presenting system behavior during viva, demonstrations, and laboratories
- Allowing users to safely reproduce and reset system scenarios

## How the System Works

The system acts as a central smart-home interface. A user can control the simulated environment through voice recognition or the manual command box.

1. The user speaks or enters a command.
2. The application interprets the command and identifies the target device or action.
3. The command is matched to a supported intent, such as turning on a light or arming security.
4. The corresponding virtual device state changes on the dashboard.
5. The system updates the status indicators, power usage, logs, and visual feedback.

For example, a command such as **"Turn on light"** identifies the living-room light as the target and the ON action as the required operation.

## Main Features

### Voice and Manual Control

- Browser-based voice recognition through the Web Speech API
- Manual text-command fallback for browsers that do not support voice recognition
- Simple natural-language intent matching
- Timestamped command and system logs
- Recognition feedback for successful and unrecognized commands

### Simulated Smart Appliances

- Living Room Light
- Ceiling Fan
- Air Conditioner
- Living Room Television

Each appliance has an ON/OFF state and an estimated power rating. When the state changes, the total power consumption is recalculated and displayed.

### Environmental Sensor Display

The dashboard simulates environmental telemetry with:

- Room temperature
- Humidity
- A DHT22-style sensor label

These readings demonstrate the kind of sensor information that a physical IoT system could collect and display.

### Security System

The security module can be:

- Armed
- Disarmed
- Triggered by a simulated perimeter breach

When an intrusion is simulated while the system is armed, the project displays a breach alert, activates the alarm state, and turns on the living-room light as a deterrent response.

### Smart Automation Scenes

- **Movie Night** turns the light off and starts the fan, air conditioner, and television.
- **Away Mode** turns off all appliances and arms the security system.
- **Reset States** restores every simulated appliance to its off state.

### Air Conditioner Control

The simulated thermostat supports:

- Target temperature adjustment from 16°C to 30°C
- Manual temperature controls
- Voice commands such as setting the AC to a chosen temperature
- Automatic activation when a temperature is selected

## Example Commands

The simulation recognizes commands such as:

```text
Turn on light
Turn off fan
Turn on television
Set AC to 22 degrees
Arm security
Disarm security
Movie night
Away mode
Turn everything off
```

Commands may be entered using the manual command input or the voice button.

## UML Relevance

This project demonstrates several concepts commonly represented in UML and software-system design:

- **Use-case model:** Actors perform actions such as controlling appliances, setting the temperature, and managing security.
- **Class and object concepts:** Devices, sensor data, system states, and commands are represented as interactive software entities.
- **State model:** Appliances can be ON or OFF, and the security system can be armed or disarmed.
- **Sequence of actions:** A user command passes through voice/text input, intent parsing, state processing, and interface feedback.
- **System activities:** Scene automation combines multiple device operations into one workflow.
- **Deployment concept:** The browser acts as the smart-home control interface in place of a full hardware deployment.

The browser-based UI can therefore be viewed as a simulated implementation of UML system behaviors.

## Technologies Used

- HTML5
- JavaScript
- Tailwind CSS
- Font Awesome
- Web Speech API
- Browser DOM and event handling

No server, database, or physical IoT device is required to run the simulation.

## Running the Project

1. Download or clone this repository.
2. Open `uml.html` in a modern web browser.
3. Use the manual command input if voice recognition is unavailable.
4. For voice commands, use a supported browser and allow microphone access.

Internet access may be required for the Tailwind CSS and Font Awesome resources loaded from CDNs.

## Educational Scope

This project is not intended to replace a complete IoT implementation. It is a **UML and interaction-focused simulation** that demonstrates how a smart-home system can receive commands, interpret intentions, update device states, process environmental information, trigger security scenarios, and execute automation scenes.

It provides a clear, accessible model of smart-home behavior without requiring real hardware, embedded firmware, or external IoT platforms.

## Project File

- `uml.html` - Complete interactive smart-home hub simulation
