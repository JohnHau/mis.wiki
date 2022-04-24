![image](https://user-images.githubusercontent.com/43105907/164954965-8c1d8003-1850-453a-b9dc-8ed89ecdea64.png)

In tutorial we will learn how to build a DIY Arduino RC transmitter. Very often I need wireless control for the projects that I make, so therefore I built this multifunctional radio controller which can be used for pretty much everything.

You can watch the following video or read the written tutorial below.


Overview
Now I can wirelessly control any Arduino project with just some small adjustments at the receiver side. This transmitter can be also used as any commercial RC transmitter for controlling RC toys, cars, drones and so on. For that purpose it just needs a simple Arduino receiver which then generates the appropriate signals for controlling those commercial RC devices.

I will explain how everything works in this video through few examples of controlling an Arduino robot car, controlling the Arduino Ant Robot from my previous video and controlling a brushless DC motor using an ESC and some servo motors.

![image](https://user-images.githubusercontent.com/43105907/164954996-839897d7-88bc-4206-be50-16eb0562ad39.png)


The radio communication of this controller is based on the NRF24L01 transceiver module which if used with an amplified antenna it can have a stable range of up to 700 meters in open space. It features 14 channels, 6 of which are analog inputs and 8 digital inputs.

![image](https://user-images.githubusercontent.com/43105907/164955023-af9a8f90-a4d2-49b1-8923-ca63b3249d6a.png)

It has two joysticks, two potentiometers, two toggle switches, six buttons and additionally an internal measuring unit consisting of an accelerometer and a gyroscope which can be also used for controlling things with just moving around or tilting the controller.


Arduino RC Transmitter Circuit Diagram
To begin with, let’s take a look at the circuit diagram. The brain of this RC controller is an Arduino Pro Mini which is powered using 2 LiPo batteries producing around 7.4 volts. We can connect them directly to the RAW pin of the Pro Mini which has a voltage regulator that reduced the voltage to 5V. Note that there are two versions of the Arduino Pro Mini, like the one I have that operates at 5V and the other operates at 3.3V.

![image](https://user-images.githubusercontent.com/43105907/164955048-291bb9a5-4259-4fee-9242-4d4ea4134954.png)

On the other hand, the NRF24L01 module strictly needs 3.3V and it’s recommended to come from a dedicated source. Therefore we need to use a 3.3V voltage regulator which is connected to the batteries and convert the 7.4V to 3.3V. Also we need to use a decoupling capacitor right next to the module in order to keep the voltage more stable, thus the radio communication will be more stable as well. The NRF24L01 module communicates with the Arduino using SPI protocol, while the MPU6050 accelerometer and gyro module uses the I2C protocol.

You can get the components needed for this Arduino Tutorial from the links below:

NRF24L01 Transceiver Module……….. Amazon / Banggood / AliExpress
NRF24L01 + PA + LNA ……………………. Amazon / Banggood / AliExpress
Potentiometer ……………………………….. Amazon / Banggood / AliExpress
Servo Motor …………………………………… Amazon / Banggood / AliExpress
Toggle Switch …………………………….….. Amazon / Banggood / AliExpress
Joystick ………………………………………….. Amazon / Banggood / AliExpress – this Joystick comes with a breakout board so you will have to desolder the Joystick from it
Joystick without breakout board ………… Ebay
Arduino Pro Mini…………………………….. Amazon / Banggood / AliExpress– You need PCB V2 or V3 version for this boards
Arduino Pro Mini like the one I used….. Ebay– PCB V1
HT7333 3.3v voltage regulator ……………. From local electronic shop – PCB V1 & PCB V2
AMS1117 3.3v voltage regulator …………… Amazon / Banggoood / AliExpress – PCB V3


PCB Design
I actually ended up utilizing all analog and digital pins of the Arduino Pro Mini. So now if I try to connect everything together using jump wires it will be quite a mess. Therefore I designed a custom PCB using the EasyEDA free online circuit design software.

![image](https://user-images.githubusercontent.com/43105907/164955089-247ea9e0-2037-4b5c-843a-646f3aed353f.png)


Here I took into consideration the ergonomics of the controller and designed it to be easily held by two hands, while all controls are within the range of the fingers. I made the edges round and added some 3mm holes so I can mount the PCB onto something later. I placed the pins for programming the Arduino Pro Mini at the top side of the controller so they can be easily accessed in case we want to reprogram the Arduino. We can also notice here that I used the RX and TX pins of the Arduino for the joystick buttons. However these two lines needs to be disconnected from anything while we are uploading the sketch to the Arduino. So therefore they are interrupted with two pins which can be then easily connected using simple jumper caps.

Please note: Make sure you have the right Arduino Pro Mini version to mach the PCB or modify the PCB design according to it. Here’s a comparison photo between the three different versions, depending on your Arduino and the voltage regulator.


![image](https://user-images.githubusercontent.com/43105907/164955109-4dbe9cd9-02e3-457a-a2d5-c1fac59465c6.png)

Here’s a link to the project files of this PCB design. These opens the three different version in separate tabs, so you can choose the one you need.

So once I finished the design, I generated the Gerber file needed for manufacturing the PCB.

Then I ordered the PCB from JLCPCB which are also the sponsor of this video.

Here we can simply drag and drop the Gerber file and once uploaded, we can review our PCB in the Gerber viewer. If everything is all right then we can go on and select the properties that we want for our PCB. This time I chose the PCB color to be black. And that’s it, now we can simply order our PCB at a reasonable price. Note that if it’s your first order from JLCPCB, you can get up to 10 PCBs for only $2.

![image](https://user-images.githubusercontent.com/43105907/164955184-d1a15394-72be-42c5-b68c-0906724ee685.png)

And here it is. I just really love how this PCB turned out in this black color. The quality of the PCB is great, and everything is exactly the same as in the design.

![image](https://user-images.githubusercontent.com/43105907/164955203-553de6ab-e838-40d5-8ba9-864ef3234c2b.png)

Assembling the PCB
Ok now we can move on with assembling the PCB. I started with a soldering the pin headers of the Arduino Pro Mini. An easy and good way to do that is to place them onto a breadboard and so they will stay firmly in place while soldering.

![image](https://user-images.githubusercontent.com/43105907/164955228-ac0eccf6-a3a1-47e9-aa4e-1fb2388ce166.png)

The Pro Mini also have pins on the sides, but note that these pins location might vary depending on the manufacturer.

![image](https://user-images.githubusercontent.com/43105907/164955243-7e3b7f4a-af61-41d8-a655-26339607a63e.png)

For the particular model that I have, I need 5 pins for each side, while leaving one GND pin empty because I used its area below on the PCB for running some traces. I soldered the Arduino Pro Mini directly onto the PCB and cut the execs length of the headers. Right next to it goes the MPU6050 accelerometer and gyroscope module.


![image](https://user-images.githubusercontent.com/43105907/164955272-14351f8f-5393-446d-9244-1c5c988cbab0.png)


Then I soldered the 3.3V voltage regulator with a capacitor next to it, and another capacitor near the NRF24L01 module. This module have three different versions and we can use any of them here.

![image](https://user-images.githubusercontent.com/43105907/164955285-e32cb0a6-3ca6-4a93-8abd-eb84b89fbf89.png)

I continued with the pins for programming the Arduino, the RX and TX pins, the power supply pins and the power switch.

Next for soldering the potentiometers to the PCB I had to extend their pins using some pin headers.

![image](https://user-images.githubusercontent.com/43105907/164955303-1a60150a-3264-424b-bcaf-d01a227e2276.png)


We can note here that I previously cut the length of the knobs so I can properly fit some caps onto them. However, we will solder the potentiometers to the PCB a bit later.

Then I inserted and soldered the two toggle switches and the two joysticks in place.

![image](https://user-images.githubusercontent.com/43105907/164955339-38362ca0-64e6-4539-8319-dce0c61281c4.png)

Finally what’s left is to solder the four push buttons. However they don’t have the proper height, so again I used pin headers to extend their pins a little bit.

And that’s it, our PCB is now ready so we can continue with making the cover for it. Because I like how the PCB looks and I want to be visible I decided to use transparent acrylic for the cover.

![image](https://user-images.githubusercontent.com/43105907/164955364-c82e2eb5-e39d-43aa-8550-2a72a23de290.png)

Here I have 4 mm tick transparent acrylic which currently have a protective foil and appears to be blue. The idea for the cover is to make two plates with the shape of the PCB and secure one of them at the top side and the other at the bottom side of the PCB.

![image](https://user-images.githubusercontent.com/43105907/164955376-7ec43c75-c554-447f-b251-641ea19483e2.png)



