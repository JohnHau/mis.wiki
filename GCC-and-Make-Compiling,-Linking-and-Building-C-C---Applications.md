1.  GCC (GNU Compiler Collection)
1.1  A Brief History and Introduction to GCC
The original GNU C Compiler (GCC) is developed by Richard Stallman, the founder of the GNU Project. Richard Stallman founded the GNU project in 1984 to create a complete Unix-like operating system as free software, to promote freedom and cooperation among computer users and programmers.

GCC, formerly for "GNU C Compiler", has grown over times to support many languages such as C (gcc), C++ (g++), Objective-C, Objective-C++, Java (gcj), Fortran (gfortran), Ada (gnat), Go (gccgo), OpenMP, Cilk Plus, and OpenAcc. It is now referred to as "GNU Compiler Collection". The mother site for GCC is http://gcc.gnu.org/. The current version is GCC 7.3, released on 2018-01-25.

GCC is a key component of so-called "GNU Toolchain", for developing applications and writing operating systems. The GNU Toolchain includes:

GNU Compiler Collection (GCC): a compiler suite that supports many languages, such as C/C++ and Objective-C/C++.
GNU Make: an automation tool for compiling and building applications.
GNU Binutils: a suite of binary utility tools, including linker and assembler.
GNU Debugger (GDB).
GNU Autotools: A build system including Autoconf, Autoheader, Automake and Libtool.
GNU Bison: a parser generator (similar to lex and yacc).
GCC is portable and run in many operating platforms. GCC (and GNU Toolchain) is currently available on all Unixes. They are also ported to Windows (by Cygwin, MinGW and MinGW-W64). GCC is also a cross-compiler, for producing executables on different platform.


![image](https://user-images.githubusercontent.com/43105907/160810625-534007d2-e8a4-475f-b696-2fb4a0f3e7e5.png)


![image](https://user-images.githubusercontent.com/43105907/160810699-15c04941-1cbb-463f-b2c5-79e676008635.png)

![image](https://user-images.githubusercontent.com/43105907/160810756-12c672da-9935-48bc-92fd-85e276796858.png)


![image](https://user-images.githubusercontent.com/43105907/160810818-732c6430-2a59-4e2c-a218-696a9fa68832.png)

![image](https://user-images.githubusercontent.com/43105907/160810884-1eb7686e-9e3e-4ff8-ab33-d9c53c71f99c.png)

![image](https://user-images.githubusercontent.com/43105907/160810949-ef2912e2-5d92-4fc3-80b5-8275eb7a6ee2.png)

![image](https://user-images.githubusercontent.com/43105907/160811015-8d5373ca-fd78-44c3-a790-bd78c5a9a285.png)

![image](https://user-images.githubusercontent.com/43105907/160811091-5493b0d2-59df-4165-9051-dad635e35e38.png)

![image](https://user-images.githubusercontent.com/43105907/160811162-79613fb4-a941-49b7-a655-f969f1b31c5c.png)

![image](https://user-images.githubusercontent.com/43105907/160811225-a30bd8a9-c54d-4d4a-a567-3bcb43f4e1cc.png)

![image](https://user-images.githubusercontent.com/43105907/160811282-429d7f17-ad4e-43df-a4f0-de9fd899aee0.png)

![image](https://user-images.githubusercontent.com/43105907/160811340-de0ccceb-3c2d-4842-b71e-abb01b565e5a.png)

![image](https://user-images.githubusercontent.com/43105907/160811377-2ade9970-b41c-46d6-b234-929663484915.png)

![image](https://user-images.githubusercontent.com/43105907/160811449-29543b34-088d-439a-8ad7-3a717b935eba.png)

![image](https://user-images.githubusercontent.com/43105907/160811519-9c8c1656-abb1-4ed1-9670-1fcd153fc155.png)

![image](https://user-images.githubusercontent.com/43105907/160811593-7bba850a-38d7-4864-b34b-bb74c53a5c0c.png)

![image](https://user-images.githubusercontent.com/43105907/160811634-f6d6aa70-c51b-43fb-99a8-4d330717f962.png)

![image](https://user-images.githubusercontent.com/43105907/160811739-287d3b86-6fcd-49de-b4cf-ac85b84354d8.png)


![image](https://user-images.githubusercontent.com/43105907/160811834-df7ad53d-810f-4bbf-a821-7e8b692eb7f5.png)

![image](https://user-images.githubusercontent.com/43105907/160811895-4c1e7377-b109-4f8e-be21-a81914f7560f.png)

![image](https://user-images.githubusercontent.com/43105907/160811949-f7270474-a4a6-4ec8-ac77-5ed6c2c4cd65.png)

![image](https://user-images.githubusercontent.com/43105907/160812018-8562a571-14d7-4482-bee9-7bc9252c8b9d.png)

![image](https://user-images.githubusercontent.com/43105907/160812103-dfe28fa5-cac4-41cf-83c0-028ec43ae206.png)

![image](https://user-images.githubusercontent.com/43105907/160812143-7484922d-393c-417b-9abe-7b2d93c8a6a1.png)

2.4  Brief Summary
I have presented the basic make features here so that you can read and understand simple makefiles for building C/C++ applications. Make is actually quite complex, and can be considered as a programming language by itself!!

REFERENCES & RESOURCES

GCC Manual "Using the GNU Compiler Collection (GCC)" @ http://gcc.gnu.org/onlinedocs.
GNU 'make' manual @ http://www.gnu.org/software/make/manual/make.html.
Robert Mecklenburg, "Managing Projects with GNU Make", 3rd Edition, 2004.
