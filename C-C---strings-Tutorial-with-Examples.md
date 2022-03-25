1- C-Style String

1.1- String
In C++ there are two types of strings, C-style strings, and C++-Style strings.
C-style strings are really arrays, but there are some different functions that are used for strings, like adding to strings, finding the length of strings, and also of checking to see if strings match.
The definition of a string would be anything that contains more than one character strung together. For example, "This" is a string. However, single characters will not be strings, though they can be used as strings.
Strings are arrays of chars. String literals are words surrounded by double quotation marks.

// Declare a C-Style String.
char mystring[] = { 't', 'h', 'i', 's', ' ', 'i', 's' ,' ', 't', 'e', 'x', 't', '\0'};

// This is a string literal.
char mystring[] = "this is text'';
StringLiteralExample.cpp

#include <stdio.h>

int main() {

   // Declare a String literal.
   char s1[] = "What is this";

   // Print out the string
   printf("Your string = %s", s1);

   fflush(stdout);

   return 0;
}

![image](https://user-images.githubusercontent.com/43105907/160080981-6230fd2b-e4cb-4b67-9d92-75ad6fee36c0.png)

![image](https://user-images.githubusercontent.com/43105907/160081043-e6113574-6cb3-483d-a3f1-960963f36532.png)

![image](https://user-images.githubusercontent.com/43105907/160081103-e747c8d9-d023-4e5b-bc31-51ee20cb7cc0.png)


StringFunctionsExample.cpp

#include <stdio.h>

// Using string library.
#include <string.h>

int main() {

   // Declare a string literal.
   char s1[] = "This is ";

   // Declare a C-Style string
   // (With null character at the end).
   char s2[] = { 't', 'e', 'x', 't', '\0' };

   // Function: size_t strlen(const char *str)
   // strlen funtion return length of the string.
   // site_t: is unsigned integer data type.
   size_t len1 = strlen(s1);
   size_t len2 = strlen(s2);

   printf("Length of s1 = %d \n", len1);
   printf("Length of s2 = %d \n", len2);

   // Declare an array with 100 elements.
   char mystr[100];

   // Function: char *strcpy(char *dest, const char *src)
   // copy s1 to mystr.
   strcpy(mystr, s1);

   // Function: char *strcat(char *dest, const char *src)
   // Using strcat function to concatenate two strings
   strcat(mystr, s2);

   // Print out content of mystr.
   printf("Your string = %s", mystr);

   fflush(stdout);

   return 0;

}

![image](https://user-images.githubusercontent.com/43105907/160081163-6b5aa6dd-83ae-402d-a9ae-c5da65242a51.png)


![image](https://user-images.githubusercontent.com/43105907/160081324-c90fc0be-a308-4b2a-88fa-c03feee7f288.png)


![image](https://user-images.githubusercontent.com/43105907/160081394-f4269dc1-5636-4b2d-b1fe-7efa8cabb7da.png)


![image](https://user-images.githubusercontent.com/43105907/160081444-8b699fde-b4f7-41b0-b2ca-7806a1b3d699.png)

![image](https://user-images.githubusercontent.com/43105907/160081492-e21e4b22-0c6e-4dbc-89af-6cfcee877a0b.png)

![image](https://user-images.githubusercontent.com/43105907/160081546-39862c0c-354e-45d4-bf64-69b503479c6a.png)

![image](https://user-images.githubusercontent.com/43105907/160081577-6e37e09b-eb18-4358-b276-cefd3ac4ab78.png)


![image](https://user-images.githubusercontent.com/43105907/160081608-8442790c-97a7-4b49-b937-8094dbfac7d9.png)

![image](https://user-images.githubusercontent.com/43105907/160081635-066d9a79-334d-4271-8f38-e965a51a3951.png)


![image](https://user-images.githubusercontent.com/43105907/160081682-7f510624-5813-45af-a5d6-78c78b38a5c9.png)


![image](https://user-images.githubusercontent.com/43105907/160081725-e7c5315c-0676-4aa1-b0f8-1492abaf7782.png)

![image](https://user-images.githubusercontent.com/43105907/160081772-6010d3b1-56ea-4267-9061-c3479e97556d.png)


![image](https://user-images.githubusercontent.com/43105907/160081831-143fd3f7-6a5d-4587-8e9a-767f1f3399ae.png)

![image](https://user-images.githubusercontent.com/43105907/160081871-0c73661d-dd7d-4285-a674-5b47d6e01464.png)


![image](https://user-images.githubusercontent.com/43105907/160081908-9011880f-8069-406b-a8ed-35fae7409a6f.png)

2.2.7- upper/lower
Although in string class does not give you a method to convert a string into uppercase or lowercase string, but you can do it with other libraries in C++.
Using transform function of namespace std:
UpperLowerDemo1.cpp

#include <iostream>
#include <algorithm>
#include <string>

using namespace std;

int main() {

    string str = "This is text";

    cout << "- str= " << str << endl;

    cout << " ----------------"  << endl;

    // Convert to uppercase
    std::transform(str.begin(), str.end(),str.begin(), ::toupper);


    cout << "- str= " << str << endl;

    // Reset str
    str =  "This is text";

    cout << " -------------- " << endl;

    // Convert to lowercase.
    std::transform(str.begin(), str.end(),str.begin(), ::tolower);

    cout << "- str= " << str << endl;
}

![image](https://user-images.githubusercontent.com/43105907/160082001-74e4e6c8-5522-44c5-9f79-f4095e9a306f.png)
