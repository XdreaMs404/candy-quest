# Candy Quest

An escape-room puzzle box built on Arduino. A player badges in, solves the challenges on the faces of the box, collects one digit of the code per challenge, and opens the box to get the candy inside.

| | |
|---|---|
| **Context** | Team project, 4 students: the industrial project of the IG2I engineering course (Centrale Lille), school year 2025-2026. |
| **Hardware** | Arduino Mega 2560 compatible board with an RFID reader, an LCD, an LED matrix, sensors, displays, buttons and a buzzer. |
| **Code** | The team's code and documents stay private. This page describes the project. |

## My part

Team project, 4 students. My part: budget and component sourcing; building the box (cutting and assembling the cardboard case, mounting and wiring each component); testing each module; a large part of the Arduino code, with help from teammates; improving and polishing the game; reviews; and much of the planning.

![Early sketch of the box](docs/early-sketch.jpg)

*Early sketch of the box*

## How a game works

1. **Badge in.** The player shows an RFID card. The box identifies the player and starts the timer.
2. **Solve the challenges, in order.** Each face of the box holds a game or a riddle:
   - **Snake** on an LED matrix, played with a joystick;
   - **Distance**: a riddle solved by moving to the right distance from the box;
   - **Tilt**: a riddle solved by tilting the box;
   - **Colour**: show the colour that answers the riddle;
   - **Light**: change the light level to the right value;
   - **LED sequence**: repeat sequences of lights with four buttons, harder each time.
3. **Collect the code.** Each challenge won shows one digit on a 7-segment display. Green LEDs show progress, and a buzzer says whether an answer is right or wrong.
4. **Open the box.** With the full code the player opens the box. The time is shown on the LCD and compared with the record.

A reset button restarts the whole game.

## Hardware

```mermaid
flowchart LR
    RFID["RFID reader + cards"] --> MEGA["Arduino Mega 2560"]
    JOY["Joystick"] --> MEGA
    SENS["4-in-1 sensor<br/>colour, distance, light"] --> MEGA
    TILT["Tilt sensor"] --> MEGA
    BTN["4 buttons + reset"] --> MEGA
    MEGA --> LCD["16x2 RGB LCD<br/>I2C bus"]
    MEGA --> MAT["8x8 RGB LED matrix<br/>Snake"]
    MEGA --> SEG["4-digit 7-segment display"]
    MEGA --> LED["Sequence and progress LEDs"]
    MEGA --> BUZ["Buzzer"]
```

| Module | Role in the game |
|---|---|
| RC522 RFID reader and cards | identifies the player and starts the timer |
| 16x2 RGB LCD on the I2C bus | messages, timer and record |
| 8x8 RGB LED matrix and joystick | the Snake game |
| 4-in-1 sensor (colour, proximity, light) | the colour, distance and light challenges |
| Tilt sensor | the tilt challenge |
| 4 buttons and 4 LEDs | the LED sequence game |
| 4-digit 7-segment display | shows the digits of the code |
| Buzzer, green LEDs, reset button | feedback and restart |

## How we worked

- **Specification first.** A functional specification lists what the box must do for each challenge (for example: the snake must grow, the box must detect when it hits an edge, the box must never give access to the candy unless every challenge is won).
- **Architecture and budget.** A component list with a role, a reference and a price for each part, and a drawing of every face of the box.
- **One unit test per module.** Each of the 12 modules was tested on its own, with a small program and its datasheet, before it went into the main program.
- **Meeting minutes.** Every session ended with minutes: decisions, a task list with an owner per task, and the next meeting.

## Contact

[LinkedIn](https://www.linkedin.com/in/alexis-hecquet-814b59350/) · [All my projects](https://github.com/XdreaMs404)
