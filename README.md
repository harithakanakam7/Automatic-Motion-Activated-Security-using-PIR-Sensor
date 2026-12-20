# IMPLEMENTATION OF AN AUTOMATIC MOTION-ACTIVATED SECURITY SYSTEM USING A PIR SENSOR

## AIM
To implement an automatic motion-activated security system using a PIR sensor and Arduino UNO to detect human movement and activate an LED as an alert indicator.

## COMPONENTS REQUIRED

### HARDWARE:
- Arduino UNO R3
- PIR Motion Sensor
- LED
- 220Ω Resistor
- Breadboard
- Jumper Wires
- USB Cable

### SOFTWARE:
- Tinkercad Circuits
- Arduino IDE

## PIN CONNECTIONS

| PIR Sensor / LED | Arduino UNO |
|---|---|
| PIR VCC | 5V |
| PIR GND | GND |
| PIR OUT | Digital Pin 2 |
| LED Anode (+) | Digital Pin 13 |
| LED Cathode (-) | GND through 220Ω resistor |

## CIRCUIT DIAGRAM

Connect the PIR sensor to Arduino UNO using the specified connections. Connect the LED to digital pin 13 through a 220Ω resistor. The PIR sensor detects human movement and sends a digital signal to the Arduino.

## PROGRAM

    const int pirPin = 2;
    const int ledPin = 13;

    void setup() {
      pinMode(pirPin, INPUT);
      pinMode(ledPin, OUTPUT);

      Serial.begin(9600);
      Serial.println("PIR Motion Detection Started");
    }

    void loop() {
      int motion = digitalRead(pirPin);

      if (motion == HIGH) {
        digitalWrite(ledPin, HIGH);
        Serial.println("Motion Detected - LED ON");
      }
      else {
        digitalWrite(ledPin, LOW);
        Serial.println("No Motion - LED OFF");
      }

      delay(200);
    }

## PROCEDURE

1. Connect the PIR sensor VCC, GND, and OUT pins to Arduino UNO.
2. Connect the LED to digital pin 13 through a 220Ω resistor.
3. Connect Arduino UNO to the computer using a USB cable.
4. Open Tinkercad Circuits or Arduino IDE.
5. Write the PIR motion detection program.
6. Initialize the PIR sensor as INPUT and LED as OUTPUT.
7. Verify and upload the program.
8. Start the simulation and observe the LED response when motion is detected.

## OUTPUT

- When motion is detected, the PIR sensor sends a HIGH signal and the LED turns ON.
- When no motion is detected, the sensor sends a LOW signal and the LED turns OFF.
- The motion detection status is displayed in the Serial Monitor at 9600 baud rate.

<img width="741" height="761" alt="image" src="https://github.com/user-attachments/assets/0cc338c4-9435-49b8-bddc-804523bdb4b2" />


## RESULT

Thus, an automatic motion-activated security system was successfully implemented using a PIR sensor and Arduino UNO to detect movement and activate an LED as an alert indicator.
