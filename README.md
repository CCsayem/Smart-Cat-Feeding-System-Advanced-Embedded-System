                                        🐾 Smart Cat Care System
                                   Advanced Embedded Systems Project


📌 Overview An IoT-based system that automates cat feeding, monitors food/water levels and room conditions, and enables remote control via MQTT and Node-RED.

🧠 System Components

Raspberry Pi – MQTT Broker + Node-RED Dashboard

Arduino Uno #1 – Sensor Publisher (Load Cell, Ultrasonic, DHT11)

Arduino Uno #2 – Actuator Subscriber (Servo Motor, DC Pump, LEDs)

🔗 Communication

MQTT Topics: catcare/temperature, catcare/feed_now, etc.

Real-time monitoring and control via smartphone/web dashboard

🛠️ How to Run

Setup Mosquitto and Node-RED on Raspberry Pi

Connect sensors to Arduino #1, actuators to Arduino #2

Upload Arduino code

Control system via Node-RED UI
