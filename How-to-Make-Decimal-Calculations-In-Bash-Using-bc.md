Decimal calculations are sometimes required in Bash. The standard calculation Bash programming idiom ($[]) is unable to provide a decimal output. Whilst we can trick it into calculating (but not generating) a decimal output by multiplying the numbers by for example a factor of 1000 and then doing an text based splitting, this is a ugly workaround and creates complex code. There is however a utility in Bash which can natively do decimal based calculations without any tricks or workarounds!

In this tutorial you will learn:

How to use bc to perform decimal calculations
How to make decimal based calculations at the Bash command line or from in your scripts
How to use variables to store the results produced by bc
How to use variables in further calculations
How to avoid Bash variable quoting errors

![image](https://user-images.githubusercontent.com/43105907/158959568-cdbaaa8b-b4aa-4307-b1c3-eb2165444f73.png)

![image](https://user-images.githubusercontent.com/43105907/158959641-36f0565b-71dd-4bf9-9b2d-df30a73f557f.png)

![image](https://user-images.githubusercontent.com/43105907/158959688-b122c281-a9c9-49cd-8659-5849d28db897.png)


