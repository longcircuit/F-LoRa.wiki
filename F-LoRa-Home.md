Welcome to the F-LoRa wiki!

Hardware of development board:
* Arduino pro-mini 3.3V 8MHz
* RFM69HW or HCW 433MHz
* DHT22 sensor
* PIR motion sensor

Embedded software test:
  Sender node: 
    Sends a sensor(dht22) reading every 15s
    Sends a notification of presence if PIR sensor detects movement
    Step 2: enable deep-sleep and wake up from interrupt

  Gateway:
    Listens continuously and prints received packets; first implementation with pro-mini
    Step 2: Raspberry Pi Gateway

