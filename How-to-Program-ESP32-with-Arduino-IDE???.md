https://www.electronicshub.org/esp32-arduino-ide/
https://arduino-esp8266.readthedocs.io/en/latest/

In this tutorial, we will learn how to install ESP32 Board in Arduino IDE and also how to program ESP32 with Arduino IDE. This tutorial is applicable for all the major Operating Systems like Windows, macOS and Linux as long as you have Arduino IDE installed. So, let’s get started.

![image](https://user-images.githubusercontent.com/43105907/165229015-53dd5211-d862-411d-afb6-3b13459f9b44.png)

NOTE: This is not an Introduction to ESP32. I made a dedicated Getting Started with ESP32 tutorial. If you are a beginner, please read that tutorial first before proceeding with this Programming ESP32 with Arduino IDE tutorial.

Outline	
Have you Installed Arduino IDE?
Preparing Arduino IDE
Installing ESP32 Board in Arduino IDE
Selecting ESP32 Development Board
Your First ESP32 Program
Programming ESP32 with Arduino IDE
Common Problems
Conclusion

![image](https://user-images.githubusercontent.com/43105907/165229068-f07b2d00-49bf-42c5-8ceb-02fd28d4dbe4.png)
![image](https://user-images.githubusercontent.com/43105907/165229157-5ebae567-2453-4fed-9089-4fadaa9a2dae.png)

![image](https://user-images.githubusercontent.com/43105907/165229181-98114242-5dca-4877-ae1a-7a52ad609e4b.png)

![image](https://user-images.githubusercontent.com/43105907/165229243-fc2b83ba-2d94-4c14-bb8e-cc8d47576867.png)

![image](https://user-images.githubusercontent.com/43105907/165229287-d3a08102-8265-4f77-ab9c-cb8994583792.png)

![image](https://user-images.githubusercontent.com/43105907/165229365-3fa667c8-b012-45ab-baf9-36c80ff85bbf.png)

![image](https://user-images.githubusercontent.com/43105907/165229410-b6fc9f42-bb50-4148-b46e-822daec70f1f.png)

![image](https://user-images.githubusercontent.com/43105907/165229445-8ea6dd5a-b398-4a17-a56a-a2cfc67e74a6.png)


#define ledPin 2

void setup()
{
  pinMode(ledPin, OUTPUT);

  digitalWrite(ledPin, HIGH);
  delay(5000);
}

void loop()
{
  digitalWrite(ledPin, HIGH);
  delay(1000);
 
  digitalWrite(ledPin, LOW);
  delay(1000);
}
view rawESP32-Arduno-IDE-Demo.ino hosted with ❤ by GitHub
There isn’t much to explain regarding the code as all we are doing is Blinking an LED.

Programming ESP32 with Arduino IDE
Now is the moment of truth. Connect a micro-USB cable to the ESP32 board and plug in the other end to a USB port on your computer. If your computer is running Windows 10 and is up to date, then you will not have any driver issues with respect to the CP2102 USB to UART Bridge.

Troubleshooting Tip

But if your computer couldn’t identify the device, then you have to install the Virtual COM Port Drivers from the official website of CP2102 (manufacturer is Silicon Labs). You can visit this link and download the appropriate driver for your operating system.

If the device is recognized by Windows, then it will be assigned a COM port. In Windows OS, go to Device Manager and get the correct COM Port number.

![image](https://user-images.githubusercontent.com/43105907/165229555-6b43e66b-496a-4d2f-9115-d44b337bc930.png)

![image](https://user-images.githubusercontent.com/43105907/165229579-f69640f9-62bc-4c4e-ade4-0dc9e6bc3193.png)

![image](https://user-images.githubusercontent.com/43105907/165229615-bf037160-06bf-49f1-b20b-8bddbba7760e.png)

You can see the LED Blinking.

Common Problems
The first problem with ESP32 Board which you might face is related to the CP2102 USB to UART Bridge Drivers. I already gave the link to download drivers.

Another problem is not putting the ESP32 in programming mode while uploading the code. Close the Serial Monitor (if it is open) and click and hold the BOOT button on the ESP32 board while clicking on the Upload button on Arduino IDE.

Once it identifies the chip, you can release the BOOT button and the code will be uploaded. To reset the microcontroller, press the EN button once.

Conclusion
A complete tutorial on Programming ESP32 with Arduino IDE. You learned how to install ESP32 Board in Arduino IDE, write your first program for ESP32 and upload the program.