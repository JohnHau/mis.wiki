![image](https://user-images.githubusercontent.com/43105907/164954117-284ba94b-1cc9-4de0-96e9-22e6fa010541.png)

In this tutorial we will learn how to make wireless communication between two Arduino boards using the nRF24L01 transceiver modules. The nRF24L01 module is very popular choice for wireless communication when using Arduino.

I have already used this module for numerous Arduino projects and you can check out some of them here:

DIY Arduino RC Transmitter
Arduino RC Airplane | 100% DIY
DIY Arduino based RC Hovercraft
Arduino Wireless Weather Station Project
You can watch the following video or read the written tutorial below. It includes everything we need to know about the nRF24L01 transceiver module, such as the module pinout, working principle, wiring and several code examples.

Overview
For explaining the wireless communication we will make two examples, the first one will be sending a simple “Hello World” message from one Arduino to another, and in the second example we will have a bi-directional communication between the Arduino boards, where using the Joystick at the first Arduino we will control the servo motor at the second Arduino, and vice versa, using the push button at the second Arduino we will control the LED at the first Arduino.

![image](https://user-images.githubusercontent.com/43105907/164954147-a16d4581-c412-44ec-a6e6-cd46f8ce39c1.png)

nRF24L01 Transceiver Module
Let’s take a closer look at the NRF24L01 transceiver module. It uses the 2.4 GHz band and it can operate with baud rates from 250 kbps up to 2 Mbps. If used in open space and with lower baud rate its range can reach up to 100 meters.

![image](https://user-images.githubusercontent.com/43105907/164954167-a2ab952e-c531-4051-b33d-c52137b8b700.png)


Here are complete specifications:

![image](https://user-images.githubusercontent.com/43105907/164954180-89edc6d5-833e-46a9-8b42-8cbffa194d40.png)


How It Works
The module can use 125 different channels which gives a possibility to have a network of 125 independently working modems in one place. Each channel can have up to 6 addresses, or each unit can communicate with up to 6 other units at the same time.

![image](https://user-images.githubusercontent.com/43105907/164954205-a2865c5e-ef2a-4167-9d46-42a78c7a9f7e.png)

The power consumption of this module is just around 12mA during transmission, which is even lower than a single LED. The operating voltage of the module is from 1.9 to 3.6V, but the good thing is that the other pins tolerate 5V logic, so we can easily connect it to an Arduino without using any logic level converters.

![image](https://user-images.githubusercontent.com/43105907/164954224-05be2b64-03ce-4fef-8f9f-7f375528da26.png)

Three of these pins are for the SPI communication and they need to be connected to the SPI pins of the Arduino, but note that each Arduino board has different SPI pins. The pins CSN and CE can be connected to any digital pin of the Arduino board and they are used for setting the module in standby or active mode, as well as for switching between transmit or command mode. The last pin is an interrupt pin which doesn’t have to be used.

Module variations
There are several variations of the NRF24L01 modules. The most popular is the one with on-board antenna. This makes the module to be more compact, but on the other hand, lowers the transmission range to a distance of about 100 meters.

![image](https://user-images.githubusercontent.com/43105907/164954247-76bb4ca6-1c75-43e6-bec8-5b03fda03f81.png)


The second variation, instead of on-board antenna, it has a SMA connector and which we can attach a duck antenna for better transmission range.

The third variation shown here, in addition to the duck antenna, it has a RFX2401C chip which includes PA (Power Amplifier) and LNA (Low-Noise Amplifier).  This amplifies the NRF24L01 signal and enables even better transmission range of up to 1000 meters in open space.


nRF24L01 Module Pinout
Here’s a detailed look at the NRF24L01 pinout, as well as the NRF24L01+ PA/LNA module.

![image](https://user-images.githubusercontent.com/43105907/164954364-161b0804-e317-4ab7-8f24-515005d83b5b.png)

Both modules, the NRF24L01 and the NRF24L01+ PA/LNA have the same pinout, so we can connect them in our circuit the same way.

How to Connect the nRF24L01 to Arduino
Here’s how we need to connect the NRF24L01 modules to the Arduino boards.

![image](https://user-images.githubusercontent.com/43105907/164954443-2152a435-bb7c-42ff-8d6f-5c3fb1e03569.png)


As I already mentioned, each Arduino board has different SPI pins, so keep that in mind when connecting the modules to your Arduino board.

![image](https://user-images.githubusercontent.com/43105907/164954473-7e03609f-abc6-4a95-a162-6d7a941e3fdc.png)





