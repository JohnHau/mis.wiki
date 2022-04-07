
https://interrupt.memfault.com/blog/i2c-in-a-nutshell





I2C is perhaps the most commonly used bus to connect ICs together. As such, firmware engineers encounter it on most projects. In this post, we explain how I2C works, explore common bugs and investigate how to debug these issues.
Like Interrupt? Subscribe to get our latest posts straight to your mailbox.

Table of Contents
Why use I2C
Anatomy of an I2C transaction
Ones and Zeroes
Start and Stop
Addresses
Reading and Writing
Ack/Nack
Clock Stretching
Debugging I2C
Incompatible Devices
Misconfigured Peripherals
I2C Address Issues
Slave device disabled or not working
Line Pull-Up
Flowchart
Closing
Why use I2C
I2C has many advantages:








It is cheaper to implement than comparable low-power buses, with fewer pins than SPI1, and a simpler physical layer than CAN2 (no differential signalling).
It supports up to 127 devices on a bus with only two pins.
It has transfer rates up to 400Kbps, which is fast enough for many human interfaces as well as fan control, temperature sensing and other low-speed contol loops.
Historically, it has been less onerous for manufacturers to include than competing protocols like Maxim’s 1-wire protocol3.
Many of the sensors and actuators in devices all around us use I2C: temperature sensors, accelerometers, gyroscopes, fans, video bridging chips, GPIO expanders, EEPROMs, …etc.

I2C is not appropriate for all applications however:

When higher bandwidth is required, SPI may be the right choice and can be found in many NOR-flash chips. MIPI can go even faster, and is often used in displays and cameras.
If reliability is a must, CAN is the bus of choice. It is found in cars and other vehicles.
When a single device is on the bus, UART may work just as well.
Anatomy of an I2C transaction
I2C is made up of two signals: a clock (SCL), and a data line (SDA). By default, the lines are pulled high by resistors. To communicate, a device pulls lines low and releases them to let them rise back to high.





![image](https://user-images.githubusercontent.com/43105907/162167229-1f302cf7-3fee-4f5b-8695-eaa0ca2b8539.png)

![image](https://user-images.githubusercontent.com/43105907/162167303-922a9167-e46b-4d82-9add-2c8d921ba368.png)

![image](https://user-images.githubusercontent.com/43105907/162167360-30b68283-078a-48f8-8036-e0444d45f423.png)

![image](https://user-images.githubusercontent.com/43105907/162167426-bd0ac5e3-bb51-444a-a3a0-54bbc6ba2cb5.png)

![image](https://user-images.githubusercontent.com/43105907/162167481-cd59a923-372c-49da-bf9a-07d0c5aa54ac.png)


![image](https://user-images.githubusercontent.com/43105907/162167526-9b6aae9a-8331-48f5-9bd5-f890a4098a80.png)


![image](https://user-images.githubusercontent.com/43105907/162167808-7102cd8f-099f-4fd6-b616-ca93fede5f92.png)


![image](https://user-images.githubusercontent.com/43105907/162167857-8aaf6489-2bfc-47f6-a2fa-13278ccc5e02.png)

![image](https://user-images.githubusercontent.com/43105907/162167914-6d3ec425-01ca-4f0e-9c3c-38e2797d21d7.png)


![image](https://user-images.githubusercontent.com/43105907/162167998-a4827b60-1657-4a67-b172-b0a2a72be3c0.png)

![image](https://user-images.githubusercontent.com/43105907/162168077-f5adbcbf-83e5-4dac-8189-ef2708292294.png)


![image](https://user-images.githubusercontent.com/43105907/162168157-d8e9aa02-8157-47c4-9e4a-8692e15f6e4f.png)


![image](https://user-images.githubusercontent.com/43105907/162168220-ec976fa4-d808-473c-bd90-e3999eff5e0d.png)


![image](https://user-images.githubusercontent.com/43105907/162168285-ab47d8e8-3b99-4382-b6e3-cf4d2baf48e7.png)


![image](https://user-images.githubusercontent.com/43105907/162168335-4ac1f759-d35a-4de4-b5f0-365016d50c95.png)

I2C buses accumulate capacitances when traces are long and devices are added to the bus. You may need stronger pull-ups to overcome it. Counter intuitively, a stronger pull-up is a weaker resistor. In doubt, go to 2K resistors. You will waste a bit of power, but your I2C signal will look great.

Flowchart
To make the process easier, we’ve put together a flowchart summarizing the I2C debugging process. You can find it below, or download it here.

![image](https://user-images.githubusercontent.com/43105907/162168589-ea277f91-4b72-428d-b47e-4c886abbf061.png)

![image](https://user-images.githubusercontent.com/43105907/162168711-2bdaa250-0f1a-4bbd-bbe0-abe5366fcab3.png)
![image](https://user-images.githubusercontent.com/43105907/162168786-c7790f03-fd5d-425c-9c6b-9a2795336ea6.png)

![image](https://user-images.githubusercontent.com/43105907/162168867-b5e11e7a-8b17-4288-b0e2-a90aea176ac7.png)

![image](https://user-images.githubusercontent.com/43105907/162168944-ef45b767-29c7-44a3-b742-086e5645541c.png)
Closing
I hope this post gave you a useful overview of I2C, and how to debug misbehaving buses and devices.

Did I miss any obscure part of the standard, or forget to mention a debugging technique you find particularly useful? Let us know in the discussion area below!

See anything you'd like to change? Submit a pull request or open an issue at GitHub

Like Interrupt? Subscribe to get our latest posts straight to your mailbox.

Reference
Wikipedia: SPI ↩

Wikipedia: CAN ↩

Wikipedia: 1-Wire ↩

TotalPhase: 10-bit vs 7-bit I2C ↩

Salae: How to Analyze I2C ↩

StackExchange: What happens if I omit the pullup resitors? ↩


François Baldassari has worked on the embedded software teams at Sun, Pebble, and Oculus. He is currently the CEO of Memfault.










