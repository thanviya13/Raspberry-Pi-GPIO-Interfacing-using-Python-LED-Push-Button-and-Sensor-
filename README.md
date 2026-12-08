# Raspberry-Pi-GPIO-Interfacing-using-Python-LED-Push-Button-and-Sensor
AIM:
To interface an LED, push button, and sensor with a Raspberry Pi using GPIO pins and control/read the connected devices using a Python program.

REQUIREMENTS:
Raspberry Pi LED 220Ω resistor Push button 10kΩ resistor (if required) Sensor (IR/PIR sensor) Breadboard Jumper wires Raspberry Pi power supply Python 3

BLINKING LED
PROCEDURE
Open Wokwi and create a new Raspberry Pi/Pico Python project.
Add an LED and a 220 Ω resistor to the circuit.
Connect the LED to a suitable GPIO pin through the resistor.
Connect the other terminal of the LED to GND.
Open the Python code editor.
Configure the selected GPIO pin as an output.
Write a Python program to turn the LED ON and OFF with a time delay.
Start the simulation by clicking the Run button.
Observe the LED blinking continuously at regular intervals.
Stop the simulation after verifying the operation
PROGRAM:
```
from machine import Pin
from time import sleep

led = Pin(15, Pin.OUT)

while True:
    led.value(1)
    sleep(2)
    led.value(0)
    sleep(1)
```
##OUTPUT: 

<img width="996" height="623" alt="image" src="https://github.com/user-attachments/assets/382e32a0-bf9f-481d-95b4-46a71d7afebf" />


PUSH BUTTON
PROCEDURE
PROCEDURE

Open the Wokwi online simulation platform and create a new Raspberry Pi/Pico Python project.
Add an LED, 220 ohm resistor, and push button to the circuit.
Connect the LED to a suitable GPIO output pin through the resistor.
Connect the other terminal of the LED to GND.
Connect the push button to a suitable GPIO input pin and GND.
Configure the push button GPIO as an input using a pull-up or pull-down configuration.
Configure the LED GPIO as an output.
Write the Python program to read the push button input.
Start the simulation.
Press the push button and observe that the LED turns ON.
Release the push button and observe that the LED turns OFF.
Stop the simulation after verifying the operation.
PROGRAM:
```
from machine import Pin
from time import sleep

led = Pin(15, Pin.OUT)
button = Pin(14, Pin.IN, Pin.PULL_UP)

while True:
    if button.value() == 0:
        led.value(1)
    else:
        led.value(0)

    sleep(0.05)
```
OUTPUT:

<img width="900" height="565" alt="image" src="https://github.com/user-attachments/assets/d7ad2bf1-e54e-46ad-ae30-b1ed8d278f9d" />


BUZZER SENSOR
PROCEDURE

Open the Wokwi online simulation platform and create a new Raspberry Pi/Pico Python project.

Add a suitable sensor and buzzer to the circuit.

Connect the sensor VCC and GND to the appropriate power and ground connections.

Connect the sensor output pin to a suitable GPIO input pin.

Connect the buzzer to a suitable GPIO output pin and GND.

Configure the sensor GPIO as an input.

Configure the buzzer GPIO as an output.

Write the Python program to continuously monitor the sensor output.

Start the simulation.

Activate the sensor and observe that the buzzer turns ON.

Deactivate the sensor and observe that the buzzer turns OFF.

Stop the simulation after verifying the operation.

PROGRAM:
```
from machine import Pin
from time import sleep

buzzer = Pin(15, Pin.OUT)

while True:
    buzzer.on()
    sleep(1)

    buzzer.off()
    sleep(1)
```
OUTPUT :

<img width="671" height="420" alt="image" src="https://github.com/user-attachments/assets/5d92ce9e-9e5a-43ad-ae71-157b3c7f86b3" />


RESULT :
Thus, the Python program was successfully executed in the Wokwi simulator and the LED interfacing, push button and sensor with buzzer was verified successfully.
