# 🪙 IR-Based ₹1 Coin Counting System

An Arduino-based coin counting prototype that uses an infrared (IR) obstacle detection sensor to automatically detect and count ₹1 Indian coins as they slide down an inclined mechanical track. The total coin count and calculated monetary value are displayed in real time on an OLED display.

## 📌 Project Overview

The IR-Based ₹1 Coin Counting System is a simple embedded electronics project designed to automate the counting of coins using an IR sensor and a microcontroller.

The system uses gravity to move coins along an inclined path. When a coin passes through the IR sensor's detection zone, the sensor sends a signal to the Arduino Uno. The Arduino processes the signal, increments the coin counter, and updates the OLED display.

The prototype demonstrates the practical application of embedded systems, sensor-based object detection, and real-time data display.

## 🎯 Objectives

- Develop a simple automated coin-counting mechanism.
- Detect passing ₹1 coins using an IR sensor.
- Count each detected coin only once.
- Display the total number of coins on an OLED display.
- Calculate and display the corresponding monetary value.
- Build a low-cost prototype using commonly available electronic components.

## ⚙️ Working Principle

The project operates using the following sequence:

1. **Coin Insertion:** A ₹1 coin is inserted into the entry section of the prototype.
2. **Gravity-Based Movement:** The coin slides down an inclined track.
3. **IR Detection:** The coin passes through the IR sensor's detection area.
4. **Signal Processing:** The IR sensor sends a digital signal to the Arduino Uno.
5. **Coin Counting:** The Arduino detects the sensor's activation and increments the counter once.
6. **Display Update:** The OLED displays the updated coin count and total monetary value.

The system uses edge detection and sensor rearming logic to prevent repeated counting while a coin remains in the detection area.

## 🔌 Hardware Components

| Component | Quantity | Purpose |
|---|---:|---|
| Arduino Uno R3 | 1 | Main microcontroller |
| IR Obstacle Detection Sensor | 1 | Coin detection |
| 0.96-inch OLED Display (SSD1306) | 1 | Displays count and value |
| Jumper Wires | As required | Electrical connections |
| Breadboard | 1 | Circuit assembly |
| Coin Sliding Track | 1 | Mechanical coin movement |
| Prototype Base/Frame | 1 | Supports the complete system |

## 🔗 Circuit Connections

### IR Sensor to Arduino Uno

| IR Sensor Pin | Arduino Pin |
|---|---|
| VCC | 5V |
| GND | GND |
| OUT | Digital Pin 2 |

### OLED Display to Arduino Uno

| OLED Pin | Arduino Pin |
|---|---|
| VCC | Supported supply voltage |
| GND | GND |
| SDA | A4 |
| SCL | A5 |

**Communication Protocol:** I2C

**OLED I2C Address:** 0x3C

## 💻 Software Requirements

- Arduino IDE
- Arduino Uno board package
- Adafruit GFX Library
- Adafruit SSD1306 Library
- Wire Library (included with Arduino IDE)

### Programming Language

C/C++ (Arduino)

## 🧠 Programming Logic

The Arduino program follows a simple event-based counting mechanism.

**1. Sensor Initialization**

The IR sensor is configured as a digital input.

**2. Coin Detection**

The Arduino continuously monitors the sensor output. When the sensor detects a coin, its output changes to the configured detection state.

**3. Double-Counting Prevention**

A Boolean flag prevents the same coin from being counted repeatedly while it remains within the sensor's detection zone.

**4. Sensor Rearming**

After the coin leaves the detection area, the sensor becomes ready to detect the next coin.

**5. Value Calculation**

Since the prototype is designed for ₹1 coins:

`Total Value = Coin Count × ₹1`

**6. OLED Display**

The OLED continuously displays the number of detected coins and the corresponding total value.

## 📟 Sample Output

```text
------------------------
   ONE RUPEE COIN
------------------------

Coins: 10

Rs: 10
```

## 📐 System Architecture

```text
       ₹1 COIN
          |
          v
   INCLINED COIN TRACK
          |
          v
      IR SENSOR
          |
          v
      ARDUINO UNO
          |
          v
     OLED DISPLAY
          |
          v
   COIN COUNT + VALUE
```

## ✨ Key Features

- Automatic coin detection.
- Gravity-based coin movement.
- Real-time coin counting.
- OLED-based visual output.
- Double-counting prevention.
- Low-cost hardware implementation.
- Simple and compact prototype design.

## 🧪 Testing and Validation

The prototype was tested by inserting ₹1 coins individually through the inclined track.

The following operations were verified:

- Detection of a coin passing through the IR sensor.
- Incrementing the count for each detected coin.
- Preventing repeated counting of a coin.
- Updating the OLED display.
- Calculating the total monetary value.

The completed prototype successfully demonstrated its intended counting functionality during testing.

## ⚠️ Limitations

- The system assumes that only ₹1 coins are inserted.
- A single reflective IR sensor detects object passage; it does not independently identify coin denomination.
- Counting reliability depends on proper sensor positioning and coin movement.
- Coins should pass individually through the detection zone.

## 🚀 Future Improvements

- Add denomination recognition for multiple Indian coins.
- Introduce automatic coin sorting.
- Improve the mechanical coin-feeding mechanism.
- Add a storage-capacity indicator.
- Integrate wireless data monitoring.
- Develop a more compact enclosure using 3D printing.

## 📚 Applications

- Educational embedded systems demonstrations.
- Basic automated coin-counting prototypes.
- Electronics and engineering exhibitions.
- Demonstration of IR-based object detection.
- Low-cost automation experiments.

## 👨‍💻 Technologies Used

- Arduino Uno R3
- Infrared Sensor Technology
- I2C Communication
- OLED Display Technology
- Embedded C/C++ Programming
- Basic Mechanical Design

## 🏁 Conclusion

The IR-Based ₹1 Coin Counting System successfully demonstrates how simple electronic components can be combined to create a practical automation prototype.

By integrating an IR sensor, Arduino Uno, and OLED display with a gravity-based mechanical arrangement, the project provides a straightforward solution for counting individually inserted ₹1 coins.

This project provided practical experience in embedded programming, sensor interfacing, hardware integration, mechanical prototyping, and real-world problem-solving.

---

**Project Status:** Completed and Successfully Tested

**Developed By:** [Your Name]

**Department:** Electrical and Electronics Engineering (EEE)

**Institution:** [Your College Name]

**Year:** 2026
