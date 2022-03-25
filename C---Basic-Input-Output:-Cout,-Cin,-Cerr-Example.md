

https://www.guru99.com/input-output-cplusplus.html


What are Streams in C++?
C++ provides users with a number of libraries that they can use to perform input/output tasks. These tasks are done in the form of byte sequences, popularly called streams.

The streams are divided into two:

Types of streams
Input Stream: This is a type of stream where the bytes flow from a device such as a keyboard to the main memory.
Output Stream: This is a type of stream where the bytes flow in the opposite direction, that is, from main memory then to the device such as display screen.
In this C++ tutorial you will learn:

What are Streams in C++?
How do streams work?
Function Table
C++ Header files for Input/ Output
std::cout
std::cin
std::cerr
std::clog
Error handling with IO streams:


![image](https://user-images.githubusercontent.com/43105907/160086029-4b9bf7ad-83f6-48ee-b37d-5b129d6d102a.png)

C++ Header files for Input/ Output
C++ provides three libraries that come with functions for performing basic input/out tasks. They include:

Iostream: It’s an acronym for standard input/output stream. This header file comes with definitions for objects like cin/ cout/cerr.
Iomanip: It’s an acronym for input/output manipulators. The library comes with functions that can be used for the manipulation of streams. It contains definitions for objects like setw, setprecision, and others.
Fstream: This is a header file for describing the file stream. It handles data that is read from file as input or that is written to a file, the output.
The cin and cout keywords are very popular in C++. They are used for taking inputs and printing outputs, respectively. To use them, you must include iostream header file in your program. The reason is that they are defined in that header file. Failure to include the iostream header file will generate an error. This results from a failure by the C++ compiler to understand the meaning of the keywords.

The major objects defined in the iostream header file are cin, cout, cerr, and clog. Let’s discuss them.

![image](https://user-images.githubusercontent.com/43105907/160086199-0490aa69-5613-4219-ab53-cd2fe0487fb5.png)

![image](https://user-images.githubusercontent.com/43105907/160086238-39d515dd-d776-465b-a08c-af71fc12c535.png)

![image](https://user-images.githubusercontent.com/43105907/160086305-e056b2ea-4763-4986-9b5d-71252a807199.png)

![image](https://user-images.githubusercontent.com/43105907/160086370-790b4de2-6235-4976-b4c7-c2d0411cc47e.png)

![image](https://user-images.githubusercontent.com/43105907/160086418-e904bb31-31cd-4b3b-aa9a-a406c1046e17.png)

![image](https://user-images.githubusercontent.com/43105907/160086481-3d368fa8-5076-48ee-843a-b7904979080e.png)

![image](https://user-images.githubusercontent.com/43105907/160086534-46f99c28-804a-4f9e-b910-62db0845d984.png)

![image](https://user-images.githubusercontent.com/43105907/160086602-2c573440-400d-477b-9e8d-e1bfb2719ee8.png)

Error handling with IO streams:
To check whether a stream is valid or not, you can use it as a Boolean.

![image](https://user-images.githubusercontent.com/43105907/160086669-ae1239a7-8e7c-48d9-9c2b-cc6684fc63a4.png)

![image](https://user-images.githubusercontent.com/43105907/160086716-ede8340f-ba63-47fa-885f-5bf83d82269a.png)
