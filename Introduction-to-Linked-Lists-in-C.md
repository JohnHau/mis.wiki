A linked list is a data structure. A data structure is nothing but how we organize and store the data in memory.
A linked list consists of various nodes, and each node contains two things: One is the data, and the other is the pointer, which will point to the next node. A linked list basically can have n nodes, and each node is connected to its next node with the help of a pointer. There are two types of linked lists: singly linked lists (SLL) and doubly linked lists (DLL).
In a SLL, we have a single pointer that’ll point to the next node and, therefore, it is called a singly linked list. In a DLL, we have two pointers: One pointer will point to the next node, and another will point to the previous node. That’s why we call it a doubly linked list.
In C programming, we use structures to create a linked list. The structure is a data type inside which we can define variables with different data types (e.g., int, char, pointer, etc.).
For creating a linked list, we’ll define the structure of our linked list (using the struct data type), which will represent what a single node in a linked list will look like. And then we’ll actually create a linked list by assigning memory to use using the malloc() function.

![image](https://user-images.githubusercontent.com/43105907/160104437-19078efb-4b8a-4780-823b-c4e8cc551d86.png)

The above code represents the structure for our linked list which contains two things. First is a variable, data, which will hold the integer value inside it. And the second is struct node *p, which is a pointer that’ll point to the next node in a linked list. Here, struct represents the structure data type, and node is the name of that structure. You can give whatever name you want to the structure.
Now, you may be having a question: Why does the pointer have the same data type as the structure? The reason behind this is the nodes in a linked list are self-referential, which simply means the pointer in a node will point to another node of the same type (in this case, the struct node).
Note that after writing the above code, the linked list won’t be created — nor will any memory be assigned to it. It’s just a template that’ll define the structure of our linked list (how our linked list will look like).
Now, let’s write a code to create a linked list by assigning it some memory using the malloc() function.

![image](https://user-images.githubusercontent.com/43105907/160104518-20945f37-1b43-4eb0-967e-a6a8e9aab298.png)

![image](https://user-images.githubusercontent.com/43105907/160104545-1e566a1b-8950-45da-ab1b-1d07f60d3a81.png)

![image](https://user-images.githubusercontent.com/43105907/160104591-6d8ebbe8-a8e1-4f7f-a67c-af469c9c1ce8.png)

![image](https://user-images.githubusercontent.com/43105907/160104647-3875e4f8-d3d0-437f-beb6-8d3c702056c3.png)

![image](https://user-images.githubusercontent.com/43105907/160104705-e2c5494f-97f9-43c5-a404-ce6b3e71a4a6.png)

![image](https://user-images.githubusercontent.com/43105907/160104743-38ef3237-e1bc-4bfa-9de3-cdf95744e5af.png)

![image](https://user-images.githubusercontent.com/43105907/160104788-a0ca70f5-5128-4333-8321-bb7fbee98954.png)

![image](https://user-images.githubusercontent.com/43105907/160104823-baf0da96-17d2-46f6-ac5f-f231a5b48a08.png)

![image](https://user-images.githubusercontent.com/43105907/160104882-5ec9d6f8-9e40-48b6-b4b0-b24a4c38b4a9.png)

![image](https://user-images.githubusercontent.com/43105907/160104922-e183adad-40d3-4447-9b94-82df004f7f63.png)

![image](https://user-images.githubusercontent.com/43105907/160104961-c4ded35b-94b4-4d49-8f5d-5544556d4c9b.png)

![image](https://user-images.githubusercontent.com/43105907/160104999-99953899-b983-4ec7-bce2-b747c7fcde02.png)

![image](https://user-images.githubusercontent.com/43105907/160105029-db376bb3-edd5-456d-9f44-eef97fba0af6.png)

![image](https://user-images.githubusercontent.com/43105907/160105067-bc4a4b97-6b75-4b12-925a-9e19aaa55075.png)

![image](https://user-images.githubusercontent.com/43105907/160105106-696c0c38-6b8a-450b-b62a-7f8bf8061c05.png)

![image](https://user-images.githubusercontent.com/43105907/160105207-5dfa9cd4-fe3e-444b-9b6f-f7d5ca4ee219.png)

![image](https://user-images.githubusercontent.com/43105907/160105245-8402f53f-4306-47bb-8e8b-4775694b5833.png)

![image](https://user-images.githubusercontent.com/43105907/160105284-77844b7c-d786-4e28-8976-3f0b7a15a86b.png)

![image](https://user-images.githubusercontent.com/43105907/160105318-aed56d0e-f4ba-4c18-8298-67ca8be4a9e8.png)

![image](https://user-images.githubusercontent.com/43105907/160105360-d4cdfd71-b465-45f0-a4ec-4c07b73fbbe5.png)

![image](https://user-images.githubusercontent.com/43105907/160105391-857f3f42-96d5-4b44-953a-52c1a29968ec.png)

![image](https://user-images.githubusercontent.com/43105907/160105432-8da3ae43-f23e-4f70-aed3-db29cf0a5886.png)

![image](https://user-images.githubusercontent.com/43105907/160105467-5991feaa-b753-4c66-ba25-659b3797a677.png)

![image](https://user-images.githubusercontent.com/43105907/160105519-f8e9d408-2f58-4d31-9f51-24930d769bbb.png)

![image](https://user-images.githubusercontent.com/43105907/160105559-f3e44b36-75d5-4441-99c6-9bcca09a53e7.png)

![image](https://user-images.githubusercontent.com/43105907/160105589-5da1358e-b14d-4626-a8e2-407e1778b799.png)

![image](https://user-images.githubusercontent.com/43105907/160105636-497d1be8-7836-4de5-8dd0-79d78306be62.png)

![image](https://user-images.githubusercontent.com/43105907/160105724-eedeeceb-5862-4ba7-9bd4-d5ac4f199d7d.png)

![image](https://user-images.githubusercontent.com/43105907/160105779-37338a2c-3b9f-4702-8a4e-f246d964a119.png)

![image](https://user-images.githubusercontent.com/43105907/160105814-7882bffd-08ff-4788-90e1-7be0d95b9477.png)

![image](https://user-images.githubusercontent.com/43105907/160105853-9140dc82-4925-401f-a9cf-81004332094a.png)
