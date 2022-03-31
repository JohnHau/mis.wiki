Introduction
In this tutorial we are going to learn how to write text to a ILI9341 display using the ESP32 and the Arduino core.

Note that the ILI9341 is actually the LCD driver (you can check the datasheet here) but, for simplicity, we will refer to the display using this name. In my case, I’m using a 2.4″ TFT display, with 240×320 pixels, bought at eBay.

There are a lot of Arduino libraries available that allow us to interact with these displays without having to worry about the lower level details. For this tutorial we are going to use the Arduino_GFX.

As shown in figure 1, you can install the library from the Arduino IDE Library Manager.

![image](https://user-images.githubusercontent.com/43105907/161005119-18b65719-9e2c-4ac3-9742-612cd926fbe0.png)

![image](https://user-images.githubusercontent.com/43105907/161005183-2d82ab6c-4a3a-4a85-a886-d61cf60d80e8.png)

![image](https://user-images.githubusercontent.com/43105907/161005248-0ac0144b-12bd-434b-a4e0-b50d28cb69f6.png)

![image](https://user-images.githubusercontent.com/43105907/161005368-17702838-28fb-4c50-8c10-295f085e58c5.png)

![image](https://user-images.githubusercontent.com/43105907/161005451-89baafff-52e6-4337-84b3-850a18a18e06.png)

![image](https://user-images.githubusercontent.com/43105907/161005513-a36a96d6-1a19-4454-a216-1e7c4e403643.png)

![image](https://user-images.githubusercontent.com/43105907/161005578-867e4ff6-cfd9-43e5-8127-d87e30cdc6e7.png)

Arduino_ESP32SPI bus = Arduino_ESP32SPI(TFT_DC, TFT_CS, TFT_SCK, TFT_MOSI, TFT_MISO);

![image](https://user-images.githubusercontent.com/43105907/161005713-137ee448-b311-4188-b1aa-de73dca2ecd0.png)

![image](https://user-images.githubusercontent.com/43105907/161005774-b706bfa2-859d-4f29-b0e0-a41cb2835f00.png)

![image](https://user-images.githubusercontent.com/43105907/161005841-c2cd57e3-8b85-40b4-96fd-5f421b8adf46.png)

#include <Arduino_GFX_Library.h>
 
#define TFT_SCK    18
#define TFT_MOSI   23
#define TFT_MISO   19
#define TFT_CS     22
#define TFT_DC     21
#define TFT_RESET  17
 
void setup(void)
{
 
  Arduino_ESP32SPI bus = Arduino_ESP32SPI(TFT_DC, TFT_CS, TFT_SCK, TFT_MOSI, TFT_MISO);
  Arduino_ILI9341 display = Arduino_ILI9341(&bus, TFT_RESET);
 
  display.begin();
  display.fillScreen(WHITE);
  display.setCursor(20, 20);
  display.setTextSize(2);
  display.setTextColor(BLUE);
  display.print("Hello world");
}
 
void loop() {}

Testing the code
To test the previous code, simply compile it and upload it to your ESP32, after wiring it to the display accordingly to the diagram shown before in figure 2.

You should obtain a result similar to figure 3. As can be seen, we get the “Hello World” message we defined in our code.

![image](https://user-images.githubusercontent.com/43105907/161006026-79096b0c-e99c-40af-958d-6271c5cf7cb6.png)
