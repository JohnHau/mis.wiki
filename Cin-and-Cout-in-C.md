https://iq.opengenus.org/cin-and-cout-in-cpp/
![image](https://user-images.githubusercontent.com/43105907/160084514-17f45cde-e660-4942-953f-eaf3cc6ce293.png)

![image](https://user-images.githubusercontent.com/43105907/160084550-5b3c953e-650b-40cc-99c6-cb555a8ec80f.png)

Headerfiles available in C++ for Input/Output Operations :

iostream - iostream stands for standard input-output stream. This header file contains definitions to objects like cin, cout, cerr etc.
iomanip - iomanip stands for input output manipulators. The methods declared in this files are used for manipulating streams. This file contains definitions of setw, setprecision etc.
fstream - This header file describes the file stream. This header file is used to handle the data being read from a file as input or data being written into the file as output.
The objects being discussed in this article are cin and cout. They are the most commonly used objects for taking inputs and printing outputs.

Standard output stream (cout)
cout is an object of the class ostream. The standard output device is the display screen. The characters are inserted into the output stream. The insertion operator (<<) is used along with cout to insert values into the stream so that the output device (monitor) can use them.

![image](https://user-images.githubusercontent.com/43105907/160084667-36395bdd-ed2b-4dd5-9021-632e311fab0a.png)


![image](https://user-images.githubusercontent.com/43105907/160084734-0d13ecd7-0e9c-46f2-a4b5-2650f0037573.png)


![image](https://user-images.githubusercontent.com/43105907/160084780-461f259e-9ffe-442d-898a-a8b4d2a30fbe.png)

![image](https://user-images.githubusercontent.com/43105907/160084824-0ee0aec3-093e-43bf-9cb2-97c6ea88ad98.png)

Output Formatting :

Formatting the output is an important part of any application, to improve the user interface and enhance the readability.

Formatting in C++ is done through the use of I/O manipulators. Most of these manipulators are available in iostream and iomanip.

The standard manipulators are :-

endl - Introduces a line break on the output stream similar to '\n'. The example was seen above .

setw() - The setw() manipulator sets the width of the field assigned for the output. It takes the size of the field (in number of characters) as argument.

![image](https://user-images.githubusercontent.com/43105907/160084895-157f8166-658d-4e07-85de-773dea39b419.png)

![image](https://user-images.githubusercontent.com/43105907/160084943-e970f38e-16a0-4e39-b8c4-025ec8f68018.png)

![image](https://user-images.githubusercontent.com/43105907/160085003-f280e904-d69d-4e43-8c72-b9436ca006e3.png)

![image](https://user-images.githubusercontent.com/43105907/160085055-ce85bf35-f77f-466e-9ba4-e73c06cc1e4b.png)

![image](https://user-images.githubusercontent.com/43105907/160085096-cd91586d-d65a-4c8c-b9d7-109cd8ccba6b.png)

![image](https://user-images.githubusercontent.com/43105907/160085133-7eb0ac1a-9b7e-4fbe-88b9-abcd57850e80.png)

![image](https://user-images.githubusercontent.com/43105907/160085207-995135e7-51c9-467d-96cc-016a57dd71ba.png)

![image](https://user-images.githubusercontent.com/43105907/160085245-bdea5c61-8078-4040-876c-d6f5a988bb8b.png)

![image](https://user-images.githubusercontent.com/43105907/160085314-89ea3faf-cad8-4e3a-8a2c-62bb12c4dc4c.png)

