As you learn about more of your microcontroller’s peripherals and start to work with more types of sensors and actuators, you will probably want to add small displays to your projects. Previously, I wrote about creating a simple program to draw data to an SSD1331 OLED display, but while they look great, the small size and low resolution can be limiting. Fortunately, the larger (and slightly cheaper) ILI9341 TFT display module uses a nearly-identical SPI communication protocol, so this tutorial will build on that previous post by going over how to draw to a 2.2″ ILI9341 module using the STM32’s hardware SPI peripheral.

![image](https://user-images.githubusercontent.com/43105907/161006654-e4315cbf-3912-4121-86d0-b4335e0e9868.png)

We’ll cover the basic steps of setting up the required GPIO pins, initializing the SPI peripheral, starting the display, and then finally drawing pixel colors to it. This tutorial won’t read any data from the display, so we can use the hardware peripheral’s MISO pin for other purposes and leave the TFT’s MISO pin disconnected. And as with my previous STM32 posts, example code will be provided for both the STM32F031K6 and STM32L031K6 ‘Nucleo’ boards.


Step 0: RCC Setup
As with most STM32 projects, the first thing we should do is enable the peripherals that we will use. In this case, that’s just GPIOA, GPIOB, and SPI1. As in previous STM32 posts, I will use the device header files provided by ST for basic peripheral variable definitions, and determine the target chip from definitions passed in from the Makefile:

![image](https://user-images.githubusercontent.com/43105907/161006745-5aeaf38e-2d38-42c6-a177-d340e48e7000.png)

![image](https://user-images.githubusercontent.com/43105907/161006792-4a8f165d-fa81-49b6-9807-2bc765034c24.png)

![image](https://user-images.githubusercontent.com/43105907/161006909-2d0b57e6-034b-4043-b27d-412513fcbb5f.png)

![image](https://user-images.githubusercontent.com/43105907/161006991-a63a08cf-1c7f-4d62-bd96-e238dd876a73.png)

![image](https://user-images.githubusercontent.com/43105907/161007037-3b1f5fe3-cffa-423f-b90c-0cf4eb9cafb3.png)

![image](https://user-images.githubusercontent.com/43105907/161007096-712b867a-7a1a-4e78-8850-b016cf70f4f4.png)

![image](https://user-images.githubusercontent.com/43105907/161007138-caa25f48-697a-44b6-acc4-05eae3c1edd2.png)

![image](https://user-images.githubusercontent.com/43105907/161007183-58c217bd-60d0-4a3d-a0f5-89cfc5432fa9.png)

![image](https://user-images.githubusercontent.com/43105907/161007250-5d5e5a91-133c-4728-b63a-4c20d83ab5ca.png)

![image](https://user-images.githubusercontent.com/43105907/161007297-140b4d83-4935-4ed3-b202-3049f6dc2a79.png)

![image](https://user-images.githubusercontent.com/43105907/161007354-5a347411-5ab6-4d45-b4af-4d82a200841c.png)

![image](https://user-images.githubusercontent.com/43105907/161007396-bc2ffab6-4672-4931-be9e-97f7acb5b6f6.png)

![image](https://user-images.githubusercontent.com/43105907/161007472-37ae2afd-607b-421e-bf93-996759746434.png)

![image](https://user-images.githubusercontent.com/43105907/161007513-92a00aa3-8b11-4de0-bee0-cf95dc24240d.png)

![image](https://user-images.githubusercontent.com/43105907/161007545-ae3142d8-e1f3-4592-a7fa-351eb44591f7.png)

![image](https://user-images.githubusercontent.com/43105907/161007579-a9e9c337-9e48-4c9c-ba8e-354a757b02f3.png)

Programming the Display
When the ILI9341 first powers on it should show a uniform bright white color, but that’s just the backlight LEDs. The display will not try to show anything at all until it is initialized. Be aware that a broken display might still show a bright white screen when power is applied, but these modules are fairly sturdy. I’ve gone so far as to pry them apart and remove the backlights, and the panels worked even after being bluntly removed from the case.
![image](https://user-images.githubusercontent.com/43105907/161007649-d2307eac-a3fc-4ec3-917c-53fc0849b7d6.png)

![image](https://user-images.githubusercontent.com/43105907/161007688-7d1b5e98-9548-4090-a5a4-a3a40082f185.png)

![image](https://user-images.githubusercontent.com/43105907/161007742-783d1c0e-fa71-4250-988a-595759c25c43.png)

![image](https://user-images.githubusercontent.com/43105907/161007808-e33659e8-ddb0-4bb5-8610-2fc2479cdc6c.png)

![image](https://user-images.githubusercontent.com/43105907/161007895-38f6f64a-f8fd-4022-8226-d54981f71120.png)

![image](https://user-images.githubusercontent.com/43105907/161007948-9bb4c632-7921-4eca-a441-f3b903b02e53.png)

![image](https://user-images.githubusercontent.com/43105907/161008016-2ff97781-999c-42af-abbb-b98ca80b2da4.png)

![image](https://user-images.githubusercontent.com/43105907/161008078-6389d6cb-775d-4d9d-aec8-66f935e12ce2.png)

![image](https://user-images.githubusercontent.com/43105907/161008170-5b3b92c0-4396-472e-aeb8-667dcda6b09c.png)

![image](https://user-images.githubusercontent.com/43105907/161008222-6c75322e-58c7-406d-875f-61b6d40a8550.png)

![image](https://user-images.githubusercontent.com/43105907/161008262-3c3bad76-a42c-4657-a6e9-3289d3e1da8b.png)
