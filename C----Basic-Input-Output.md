![image](https://user-images.githubusercontent.com/43105907/160087480-9c0c2feb-ec6f-4928-9a36-a8644325a60e.png)

![image](https://user-images.githubusercontent.com/43105907/160087532-f61e43af-98ca-472b-b84e-ada5a0da96f5.png)

![image](https://user-images.githubusercontent.com/43105907/160087588-55935845-d264-4e6a-88f0-d9959dc5fc61.png)

The endl manipulator produces a newline character, exactly as the insertion of '\n' does; but it also has an additional behavior: the stream's buffer (if any) is flushed, which means that the output is requested to be physically written to the device, if it wasn't already. This affects mainly fully buffered streams, and cout is (generally) not a fully buffered stream. Still, it is generally a good idea to use endl only when flushing the stream would be a feature and '\n' when it would not. Bear in mind that a flushing operation incurs a certain overhead, and on some devices it may produce a delay.

![image](https://user-images.githubusercontent.com/43105907/160087663-33fc1b43-3ad9-4b0d-96d2-0f4f243a2c38.png)

![image](https://user-images.githubusercontent.com/43105907/160087713-a8b2cb3e-16f5-4cbe-8c85-cd0ff43e9665.png)

![image](https://user-images.githubusercontent.com/43105907/160087798-2a4fc7db-1fc1-4621-81eb-6362b9c251ab.png)

![image](https://user-images.githubusercontent.com/43105907/160087867-c52a57d4-a3b1-424c-8c7f-68f6cb3a5ecb.png)

In this example, we acquire numeric values from the standard input indirectly: Instead of extracting numeric values directly from cin, we get lines from it into a string object (mystr), and then we extract the values from this string into the variables price and quantity. Once these are numerical values, arithmetic operations can be performed on them, such as multiplying them to obtain a total price.

With this approach of getting entire lines and extracting their contents, we separate the process of getting user input from its interpretation as data, allowing the input process to be what the user expects, and at the same time gaining more control over the transformation of its content into useful data by the program.