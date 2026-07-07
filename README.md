# mux-dimux-using-ATmega328mc
This project presents a simple and interactive implementation of Multiplexer (MUX) and Demultiplexer (DEMUX) using the Arduino Uno (ATmega328P). Instead of using dedicated logic ICs, the system uses programmable digital pins to replicate the behavior of these fundamental digital circuits.


# Arduino-Based MUX/DEMUX Kit
 
## 📌 Overview

This project demonstrates how to implement **Multiplexer (MUX)** and **Demultiplexer (DEMUX)** functionality using an Arduino Uno (ATmega328P). It is designed for students and beginners to understand digital logic concepts through practical implementation.

---
 
## 🎯 Objectives

* Simulate MUX and DEMUX operations using a microcontroller
* Understand selection lines and signal routing
* Provide a hands-on learning kit for digital electronics

---

## 🛠️ Components Required

* Arduino Uno (ATmega328P)
* Breadboard
* Jumper wires
* LEDs (for output indication)
* Push buttons or switches (for inputs & select lines)
* Resistors (220Ω for LEDs, 10kΩ for pull-down)

---

## ⚙️ Working Principle

### 🔹 Multiplexer (MUX)

* Multiple inputs are given to Arduino
* Select lines determine which input is passed to output
* Output is displayed using an LED

### 🔹 Demultiplexer (DEMUX)

* One input signal is routed to one of many outputs
* Select lines control which output receives the signal
* Output is visualized through LEDs

---

## 🔌 Pin Configuration (Example)

| Function        | Arduino Pin       |
| --------------- | ----------------- |
| Input Lines     | D2, D3, D4, D5    |
| Select Lines    | D6, D7            |
| Output (MUX)    | D8                |
| Outputs (DEMUX) | D9, D10, D11, D12 |

---

## 💻 Sample Arduino Code

```cpp
// 4:1 Multiplexer Example

int inputs[] = {2, 3, 4, 5};
int selectPins[] = {6, 7};
int outputPin = 8;

void setup() {
  for(int i=0; i<4; i++) pinMode(inputs[i], INPUT);
  for(int i=0; i<2; i++) pinMode(selectPins[i], INPUT);
  pinMode(outputPin, OUTPUT);
}

void loop() {
  int s0 = digitalRead(selectPins[0]);
  int s1 = digitalRead(selectPins[1]);

  int index = s0 + (s1 * 2);
  int selectedInput = digitalRead(inputs[index]);

  digitalWrite(outputPin, selectedInput);
}
```

---

## 📊 Applications

* Digital electronics labs
* Educational trainer kits
* Logic circuit simulation
* Embedded systems learning

---

## 🚀 Future Enhancements

* Add LCD display for output visualization
* Implement control via Bluetooth/Wi-Fi
* Expand to 8:1 MUX or 1:8 DEMUX
* Create PCB-based trainer kit

---

## 🤝 Contribution

Feel free to fork this repository, improve the design, and submit pull requests.

---

## 🙌 Acknowledgment

This project is intended for educational purposes to help students understand fundamental digital logic concepts using Arduino.
