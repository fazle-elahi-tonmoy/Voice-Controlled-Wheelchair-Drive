# Voice Controlled Smart Wheelchair

A custom voice-controlled wheelchair built using the Voice Recognition Module V3 and Arduino.

Unlike conventional voice-controlled robotic projects that rely on predefined voice commands programmed into firmware, this system allows users to train their own voice commands directly from the wheelchair interface. The trained commands are stored inside the Voice Recognition Module and can later be used to drive the wheelchair without requiring a computer.

The project was developed to explore accessible mobility solutions for physically challenged individuals who may find conventional joystick-based wheelchairs difficult to operate.

---

# Project Overview

This wheelchair can be controlled using spoken voice commands.

The user can:

- Train new voice commands
- Replace existing commands
- Drive the wheelchair using voice
- Use manual push-button controls
- Stop the wheelchair instantly

The system combines:

- Voice Recognition Module V3
- Arduino Based Motor Control
- User Training Interface
- Manual Backup Control

into a single assistive mobility platform.

---

# Why This Project?

Many commercially available powered wheelchairs rely on:

- Joysticks
- Switch Panels
- Specialized Control Interfaces

These systems can become difficult to use for people with:

- Limited hand mobility
- Neuromuscular disorders
- Temporary injuries
- Age-related motor impairments

The goal of this project was to create a simple and low-cost wheelchair control system that could be operated entirely through voice commands.

---

# Features

## Voice Controlled Driving

The wheelchair responds to trained voice commands.

Supported actions:

- Move Forward
- Move Reverse
- Stop

---

## User Trainable Commands

One of the most important features of the project.

The wheelchair does not require predefined words.

Users can teach their own commands such as:

```text
Go
Move
Forward
Proceed
```

or even words from any language.

---

## Built-In Training Interface

Training is performed directly from the wheelchair.

No computer is required.

No firmware modification is required.

---

## Manual Backup Control

The same button used for training can also act as a manual control interface.

This provides emergency operation even if voice recognition is unavailable.

---

## Visual Feedback

An onboard LED provides status indication during:

- Training
- Command Recognition
- User Interaction

---

# Hardware Used

| Component | Purpose |
|------------|----------|
| Arduino Nano | Main Controller |
| Voice Recognition Module V3 | Speech Recognition |
| BTS7960 / Motor Driver | Wheelchair Motor Control |
| DC Motors | Wheelchair Movement |
| Push Button | Training and Manual Control |
| Status LED | User Feedback |
| Battery System | Power Source |

---

# System Architecture

```text
           User Voice
                │
                ▼

    Voice Recognition Module V3
                │
                ▼

            Arduino
                │
                ▼

         Motor Controller
                │
                ▼

          Wheelchair Motors
```

---

# Working Principle

The Voice Recognition Module continuously listens for trained voice patterns.

When a command is recognized:

```text
Voice Command
        │
        ▼

Pattern Match
        │
        ▼

Command ID
        │
        ▼

Motor Action
```

The Arduino receives the recognized command ID and drives the motors accordingly.

---

# Voice Recognition Module V3

The project uses:

```cpp
VR myVR(2,3);
```

The module communicates through software serial.

```text
TX → Pin 2
RX → Pin 3
```

Communication speed:

```cpp
myVR.begin(9600);
```

---

# Voice Command Storage

The Voice Recognition Module internally stores trained words.

From the code:

```cpp
myVR.load((uint8_t)0);
myVR.load((uint8_t)1);
myVR.load((uint8_t)2);
```

Three trained records are loaded.

| Record | Function |
|----------|-----------|
| 0 | Forward |
| 1 | Reverse |
| 2 | Stop |

---

# Voice Training System

This is the most unique feature of the project.

When the training button is pressed during startup:

```cpp
if (!digitalRead(sw))
training();
```

the wheelchair enters training mode.

---

# Training Workflow

```text
Power On
      │
      ▼

Hold Training Button
      │
      ▼

Training Mode
      │
      ▼

Select Command Slot
      │
      ▼

Speak Command
      │
      ▼

Voice Stored
```

---

# Multi-Press Training Selection

The firmware uses a custom multi-press detection system.

The button press count determines which command will be trained.

---

## Single Press

```text
Train Record 0
```

Function:

```text
Forward Command
```

---

## Double Press

```text
Train Record 1
```

Function:

```text
Reverse Command
```

---

## Triple Press

```text
Train Record 2
```

Function:

```text
Stop Command
```

---

# Training Algorithm

From the code:

```cpp
myVR.train((uint8_t)r-1, buf);
```

where:

```text
1 Press → Record 0
2 Press → Record 1
3 Press → Record 2
```

The Voice Recognition Module then records the spoken word.

---

# LED Training Feedback

During training:

```cpp
digitalWrite(led,!digitalRead(led));
```

the LED continuously blinks.

This indicates:

```text
Waiting For User Input
```

Once training completes:

```cpp
digitalWrite(led,0);
```

the LED turns off.

---

# Voice Recognition Algorithm

The system continuously checks:

```cpp
myVR.recognize(buf,50);
```

If a trained command is detected:

```cpp
ret > 0
```

the corresponding action is executed.

---

# Command Processing

The recognized command is stored in:

```cpp
buf[1]
```

The firmware then executes:

```cpp
switch(buf[1])
```

to determine the required movement.

---

# Forward Command

Recognized Record:

```text
Record 0
```

Firmware:

```cpp
digitalWrite(mf,1);
digitalWrite(mb,0);
```

Result:

```text
Wheelchair Moves Forward
```

---

# Reverse Command

Recognized Record:

```text
Record 1
```

Firmware:

```cpp
digitalWrite(mf,0);
digitalWrite(mb,1);
```

Result:

```text
Wheelchair Moves Backward
```

---

# Stop Command

Recognized Record:

```text
Record 2
```

Firmware:

```cpp
digitalWrite(mf,0);
digitalWrite(mb,0);
```

Result:

```text
Wheelchair Stops
```

---

# Recognition Feedback

Whenever a command is successfully recognized:

```cpp
digitalWrite(led,1);
delay(100);
digitalWrite(led,0);
```

The LED flashes briefly.

This confirms:

```text
Voice Command Accepted
```

---

# Manual Backup Control

The wheelchair can also be controlled manually.

The same multi-press button provides backup operation.

---

## Single Press

```text
Emergency Stop
```

Firmware:

```cpp
mf = 0
mb = 0
```

---

## Double Press

```text
Forward
```

Firmware:

```cpp
mf = 1
mb = 0
```

---

## Triple Press

```text
Reverse
```

Firmware:

```cpp
mf = 0
mb = 1
```

---

# Custom Multi-Press Detection Algorithm

One particularly interesting part of the project is the button interface.

Instead of using multiple buttons, the system counts button presses.

The firmware:

```cpp
push(sw);
```

tracks:

```text
1 Press
2 Presses
3 Presses
```

within a one-second window.

This minimizes hardware requirements while providing multiple functions.

---

# Safety Considerations

The project includes:

### Dedicated Stop Command

Users can instantly stop the wheelchair.

---

### Manual Override

Operation remains possible even if voice recognition fails.

---

### Training Isolation

Voice training only occurs during startup.

This prevents accidental command overwriting during normal operation.

---

# Applications

- Assistive Mobility Research
- Voice Controlled Wheelchairs
- Accessibility Projects
- Rehabilitation Engineering
- Human Machine Interaction
- Embedded Systems Education
- Voice Recognition Research

---

# Repository Structure

```text
Voice_Controlled_Wheelchair/

├── V3_Motor_Driving.ino
├── button.ino
│
├── images/
│   └── wheelchair.jpg
│
└── README.md
```

---

# Future Improvements

Potential future upgrades include:

- Left Turn Command
- Right Turn Command
- Speed Control Commands
- Obstacle Detection
- Emergency Collision Avoidance
- Voice Confirmation Feedback
- Battery Monitoring
- GSM Emergency Alert System
- Bluetooth Configuration Interface
- AI-Based Speech Recognition

---

# Developer

**Developed by:**  
Fazle Elahi Tonmoy

Robotics Engineer  
Founder, Robodemy

Specializing in:

- Assistive Technology
- Robotics
- Embedded Systems
- Human Machine Interfaces
- STEM Innovation

---

# License

This project is released for educational, research, and assistive technology development purposes.

You are welcome to study, modify, and adapt the project for learning, research, and non-commercial applications.

Attribution is appreciated when using this project as a reference for educational or accessibility-focused developments.