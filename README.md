# Gesture Controlled Robot

A wireless gesture-controlled robotic car that moves based on hand movements. The system uses an accelerometer-based glove to detect hand orientation and sends commands to a robot through Bluetooth. The robot interprets these commands and controls its motors accordingly. 

---

## Project Overview

This project replaces traditional joystick/remote control with **hand gestures**. A user wears a gesture controller glove equipped with an MPU-6050 accelerometer. The accelerometer measures hand orientation; an Arduino Nano processes the data, maps it to motion commands, and transmits single-character commands (e.g., `F`, `B`, `L`, `R`, `S`) to the robot via Bluetooth (HC-05). The robot Arduino decodes commands and drives the motors using an L293/L298 motor driver. 

**Supported actions**

* Forward (`F`)
* Backward (`B`)
* Turn left (`L`)
* Turn right (`R`)
* Stop (`S`)

---

## System Architecture

Two main units:

### Gesture Control Unit (Transmitter)

* MPU-6050 accelerometer
* Arduino Nano
* Bluetooth/RF transmitter (HC-05 recommended)
* Power source (battery)
* Glove/fixture for user

### Robot Unit (Receiver)

* Arduino Nano
* HC-05 Bluetooth module
* L293 / L298 motor driver
* Two DC motors (differential drive)
* Chassis and wheels
* Battery pack

See the block diagram in the project report (page 15) for component interconnections. 

---

## Hardware Components (example)

| Component         | Purpose                                           |
| ----------------- | ------------------------------------------------- |
| Arduino Nano      | Main controller (transmitter & receiver nodes)    |
| MPU-6050          | 3-axis accelerometer + gyro for gesture detection |
| HC-05 Bluetooth   | Wireless serial link between glove and robot      |
| L293 / L298       | Motor driver to switch motor directions/current   |
| DC Motors (×2)    | Left and right wheel drive                        |
| Chassis           | Mechanical platform                               |
| 9V / battery pack | Power supply for motors and electronics           |

---

## Software / Tools

* Arduino IDE
* Wire / I2C libraries for MPU-6050
* Serial communication (9600 bps recommended)

---

## Wiring / Circuit Notes

* Arduino TX/RX ↔ HC-05 RX/TX (crossed)
* Motor driver inputs connected to Arduino digital pins (e.g., `IN1..IN4`)
* Motor driver power supply separate from Arduino 5V (ensure common GND)
* See circuit diagram on page 14 of the report for a breadboard-level wiring visual. 

---

## Example Arduino Receiver Code (robot)

```cpp
// Motor driver pins
#define IN1 2
#define IN2 3
#define IN3 4
#define IN4 5

char command;

void setup() {
  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);
  Serial.begin(9600); // HC-05 default
}

void loop() {
  if (Serial.available() > 0) {
    command = Serial.read();
    switch (command) {
      case 'F': forward();  break;
      case 'B': backward(); break;
      case 'L': left();     break;
      case 'R': right();    break;
      case 'S': stop();     break;
      default:  stop();     break;
    }
  }
}

void forward() {
  digitalWrite(IN1, HIGH); digitalWrite(IN2, LOW);
  digitalWrite(IN3, HIGH); digitalWrite(IN4, LOW);
}

void backward() {
  digitalWrite(IN1, LOW); digitalWrite(IN2, HIGH);
  digitalWrite(IN3, LOW); digitalWrite(IN4, HIGH);
}

void left() {
  digitalWrite(IN1, LOW); digitalWrite(IN2, HIGH);
  digitalWrite(IN3, HIGH); digitalWrite(IN4, LOW);
}

void right() {
  digitalWrite(IN1, HIGH); digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW); digitalWrite(IN4, HIGH);
}

void stop() {
  digitalWrite(IN1, LOW); digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW); digitalWrite(IN4, LOW);
}
```

---

## Gesture Processing (transmitter) — high level

1. Read raw accelerometer (X, Y, Z) from MPU-6050 over I2C.
2. Apply simple filtering / averaging to reduce noise.
3. Map orientation thresholds to commands:

   * tilt forward → `F`
   * tilt backward → `B`
   * tilt left → `L`
   * tilt right → `R`
   * neutral / flat → `S`
4. Send the single-character command over Serial to HC-05.

Calibration of thresholds is necessary per user.

---

## Performance & Evaluation

* **Responsiveness:** Near real-time for small-angle gestures when thresholds and sampling are tuned.
* **Range:** Typical Bluetooth range ≈ 10–15 m (line of sight).
* **Power:** Moderate — motor usage dominates battery drain.
* **Accuracy:** Good for basic directional gestures when calibrated; susceptible to drift/noise without filtering.

---

## Limitations

* Only basic gestures supported (F/B/L/R/S).
* No obstacle detection — robot can collide without sensors.
* No feedback channel implemented (no confirmation from robot to controller).
* Requires per-user calibration for reliable results.
* Limited battery runtime for continuous motor use.

---

## Suggested Improvements

* Add ultrasonic / IR sensors for obstacle detection and avoidance.
* Use ESP32 to consolidate Wi-Fi + BLE and more processing headroom.
* Implement PWM motor speed control for smooth acceleration.
* Add a simple ACK/heartbeat from robot to controller for command confirmation.
* Replace thresholding with ML classifier for richer gesture vocabulary.

---

## Project Images & Diagrams

* Circuit diagram: page 14 of the report (breadboard + HC-05 + motor driver). 
* Block diagram: page 15 (component flow: power → Arduino → motor driver → motors). 
* Prototype photos: pages 16–17 (assembled chassis and electronics). 

---

## References

Sources used and related reading are listed in the project report (references section). For full report, diagrams, images, and code snippets, see the uploaded project file. 

---

## Authors

* Shiven Pundir
* Mohammed Hasan Rizvi

Guru Gobind Singh Indraprastha University

---

