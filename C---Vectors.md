In this tutorial, we will learn about vectors in C++ with the help of examples.

In C++, vectors are used to store elements of similar data types. However, unlike arrays, the size of a vector can grow dynamically.

That is, we can change the size of the vector during the execution of a program as per our requirements.

Vectors are part of the C++ Standard Template Library. To use vectors, we need to include the vector header file in our program.

![image](https://user-images.githubusercontent.com/43105907/160064183-af36dfe1-7555-4cc6-a4a2-05c673b021a8.png)

![image](https://user-images.githubusercontent.com/43105907/160064203-cbe12bb4-f0f0-4758-82c1-8a74f7a27d7e.png)

![image](https://user-images.githubusercontent.com/43105907/160064234-10032ad3-3ce5-4628-ae6b-90d33054d4c7.png)

Example: C++ Vector Initialization
#include <iostream>
#include <vector>
using namespace std;

int main() {

  // initializer list
  vector<int> vector1 = {1, 2, 3, 4, 5};

  // uniform initialization
  vector<int> vector2{6, 7, 8, 9, 10};

  // method 3
  vector<int> vector3(5, 12);

  cout << "vector1 = ";

  // ranged loop
  for (const int& i : vector1) {
    cout << i << "  ";
  }

  cout << "\nvector2 = ";

  // ranged loop
  for (const int& i : vector2) {
    cout << i << "  ";
  }

  cout << "\nvector3 = ";

  // ranged loop
  for (int i : vector3) {
    cout << i << "  ";
  }

  return 0;
}

Output

vector1 = 1  2  3  4  5  
vector2 = 6  7  8  9  10  
vector3 = 12  12  12  12  12 
Here, we have declared and initialized three different vectors using three different initialization methods and displayed their contents.


Basic Vector Operations
The vector class provides various methods to perform different operations on vectors. We will look at some commonly used vector operations in this tutorial:

Add elements
Access elements
Change elements
Remove elements

![image](https://user-images.githubusercontent.com/43105907/160064390-7948f151-f76b-4efb-aa81-b51a29002361.png)

![image](https://user-images.githubusercontent.com/43105907/160064416-76a5296c-1a6e-4dde-abd9-bc25fd0a6767.png)

![image](https://user-images.githubusercontent.com/43105907/160064797-6355382c-1e1f-4a02-b8fd-5ba37ad76535.png)

![image](https://user-images.githubusercontent.com/43105907/160064823-3c8438f9-ee08-433e-9d04-1d6839cfcb19.png)

![image](https://user-images.githubusercontent.com/43105907/160064932-1067b004-2e6a-4bc4-9dff-03bfeef528cd.png)

![image](https://user-images.githubusercontent.com/43105907/160064961-2b811470-15db-4bc9-aeec-dfb75617b75a.png)

![image](https://user-images.githubusercontent.com/43105907/160064985-0bc244ac-c41c-4c98-96f1-950d22a2c045.png)

![image](https://user-images.githubusercontent.com/43105907/160065005-704eb6d0-9b59-4094-9149-befe171f3cac.png)

![image](https://user-images.githubusercontent.com/43105907/160065035-f723e13a-1fd1-482a-aae6-6247f488f64a.png)

![image](https://user-images.githubusercontent.com/43105907/160065071-44ab1b23-a8dd-471a-8aae-f40fc361fa26.png)

![image](https://user-images.githubusercontent.com/43105907/160065105-9063258d-a283-4471-9e3b-c502154d48f4.png)

![image](https://user-images.githubusercontent.com/43105907/160065173-c74ec77a-e771-4fc6-904b-3cd3846f0db3.png)

![image](https://user-images.githubusercontent.com/43105907/160065226-e7809caa-186c-4135-b124-2430b9d6a711.png)

![image](https://user-images.githubusercontent.com/43105907/160065258-b9433c2a-9ba3-4b02-9ac3-36cebba50778.png)

