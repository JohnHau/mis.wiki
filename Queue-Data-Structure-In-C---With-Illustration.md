A Brief Introduction To Queue In C++ With Illustration.

The queue is a basic data structure just like a stack. In contrast to stack that uses the LIFO approach, queue uses the FIFO (first in, first out) approach. With this approach, the first item that is added to the queue is the first item to be removed from the queue. Just like Stack, the queue is also a linear data structure.

In a real-world analogy, we can imagine a bus queue where the passengers wait for the bus in a queue or a line. The first passenger in the line enters the bus first as that passenger happens to be the one who had come first.

What You Will Learn: [hide]

Queue In C++
Basic Operations
Enqueue
Dequeue
Illustration
Array Implementation For Queue
Stack Vs. Queue
Applications Of Queue
Conclusion
Recommended Reading

![image](https://user-images.githubusercontent.com/43105907/160095558-49fa8435-fe3e-4563-a82f-be8db4822d36.png)

![image](https://user-images.githubusercontent.com/43105907/160095592-77f20def-510c-46ef-98db-1d112ad007e1.png)

![image](https://user-images.githubusercontent.com/43105907/160095652-70ce1689-ea23-4e72-9ba4-2ff0dbf9116a.png)

![image](https://user-images.githubusercontent.com/43105907/160095703-a04956ab-7444-4644-82f6-6c29e971927d.png)

Array Implementation For Queue
Let us implement the queue data structure using C++.
#include <iostream>
#define MAX_SIZE 5
using namespace std;
 
class Queue {
private:
int myqueue[MAX_SIZE], front, rear;
     
public:
Queue(){
front = -1;
rear = -1;
    }
     
boolisFull(){
if(front == 0 && rear == MAX_SIZE - 1){
return true;
        }
return false;
    }
     
boolisEmpty(){
if(front == -1) return true;
else return false;
    }
     
void enQueue(int value){
if(isFull()){
cout << endl<< "Queue is full!!";
        } else {
if(front == -1) front = 0;
rear++;
myqueue[rear] = value;
cout << value << " ";
        }
    }
int deQueue(){
int value;
if(isEmpty()){
cout << "Queue is empty!!" << endl; return(-1); } else { value = myqueue[front]; if(front >= rear){      //only one element in queue
front = -1;
rear = -1;
            } 
else {
front++;
            }
cout << endl << "Deleted => " << value << " from myqueue";
return(value);
        }
    }
     
    /* Function to display elements of Queue */
void displayQueue()
    { 
int i;
if(isEmpty()) {
cout << endl << "Queue is Empty!!" << endl;
        }
else {
cout << endl << "Front = " << front;
cout << endl << "Queue elements : ";
for(i=front; i<=rear; i++)
cout << myqueue[i] << "\t";
cout << endl << "Rear = " << rear << endl;
        }
    }
};
int main()
{
    Queue myq;
     
myq.deQueue();      //deQueue 
     
cout<<"Queue created:"<<endl; myq.enQueue(10); myq.enQueue(20); myq.enQueue(30); myq.enQueue(40); myq.enQueue(50); //enqueue 60 => queue is full 
myq.enQueue(60);
     
myq.displayQueue();
     
    //deQueue =>removes 10
myq.deQueue();
     
    //queue after dequeue
myq.displayQueue();
     
return 0;
}
![image](https://user-images.githubusercontent.com/43105907/160095864-f55d999d-def4-44be-b522-a0dfd67bb00e.png)

Given below is the Java implementation of the queue data structure.

// A class representing a queue 
class Queue 
{ 
int front, rear, size; 
int  max_size; 
int myqueue[]; 
 
public Queue(int max_size) { 
this.max_size = max_size; 
front = this.size = 0;  
rear = max_size - 1; 
myqueue = new int[this.max_size]; 
             
    } 
        
    //if size = max_size , queue is full  
boolean isFull(Queue queue) 
{  return (queue.size == queue.max_size); 
    } 
        
    // size = 0, queue is empty 
boolean isEmpty(Queue queue) 
{  return (queue.size == 0); } 
        
    // enqueue - add an element to the queue 
void enqueue( int item) 
    { 
if (isFull(this)) 
return; 
this.rear = (this.rear + 1)%this.max_size; 
this.myqueue[this.rear] = item; 
this.size = this.size + 1; 
System.out.print(item + " " ); 
    } 
    // dequeue - remove an elment from the queue
int dequeue() 
    { 
if (isEmpty(this)) 
return Integer.MIN_VALUE; 
            
int item = this.myqueue[this.front]; 
this.front = (this.front + 1)%this.max_size; 
this.size = this.size - 1; 
        return item; 
    } 
        
    // move to front of the queue 
int front() 
    { 
if (isEmpty(this)) 
return Integer.MIN_VALUE; 
            
return this.myqueue[this.front]; 
    } 
         
    // move to the rear of the queue
int rear() 
    { 
if (isEmpty(this)) 
return Integer.MIN_VALUE; 
            
return this.myqueue[this.rear]; 
    } 
} 
    
// main class 
class Main 
{     
public static void main(String[] args)  
    { 
        Queue queue = new Queue(1000); 
             
System.out.println("Queue created as:");
queue.enqueue(10); 
queue.enqueue(20); 
queue.enqueue(30); 
queue.enqueue(40); 
         
System.out.println("\nElement " + queue.dequeue() +    " dequeued from queue\n"); 
System.out.println("Front item is " +    queue.front()); 
System.out.println("Rear item is " +     queue.rear()); 
    } 
}
Output:

Queue created as:
10    20     30     40
Element 10 dequeued from queue

Front item is 20
Rear item is 40

Above implementation is similar to the C++ implementation.

Next, let us implement the queue in C++ using a linked list.

Linked List Implementation for Queue:

#include <iostream>
using namespace std;
struct node {
int data;
struct node *next;
};
struct node* front = NULL;
struct node* rear = NULL;
struct node* temp;
void Insert(int val) {
if (rear == NULL) {
rear = new node;
rear->next = NULL;
rear->data = val;
front = rear;
     } else {
temp=new node;
rear->next = temp;
temp->data = val;
temp->next = NULL;
rear = temp;
   }
}
void Delete() {
temp = front;
if (front == NULL) {
cout<<"Queue is empty!!"<<endl; } else if (temp->next != NULL) {
temp = temp->next;
cout<<"Element deleted from queue is : "<<front->data<<endl;
free(front);
front = temp;
   } else {
cout<<"Element deleted from queue is : "<<front->data<<endl;
free(front);
front = NULL;
rear = NULL;
   }
}
void Display() {
temp = front;
if ((front == NULL) && (rear == NULL)) {
cout<<"Queue is empty"<<endl;
return;
   }
while (temp != NULL) {
cout<<temp->data<<" "; temp = temp->next;
   }
cout<<endl;
}
int main() {
    
cout<<"Queue Created:"<<endl;
Insert(10);
Insert(20);
Insert(30);
Insert(40);
Insert(50);
Display();
Delete();
cout<<"Queue after one deletion: "<<endl;
Display();
       
return 0;
}
Output:

Queue Created:
10       20       30        40        50
Element deleted from queue is: 10
Queue after one deletion:
20   30    40   50

Stack Vs. Queue
Stacks and queues are secondary data structures which can be used to store data. They can be programmed using the primary data structures like arrays and linked lists. Having discussed both the data structures in detail, it’s time to discuss the main differences between these two data structures.

Stacks	Queues
Uses LIFO (Last in, First out) approach.	Uses FIFO (First in, First out) approach.
Items are added or deleted from only one end called “Top” of the stack.	Items are added from “Rear” end of the queue and are removed from the “front” of the queue.
The basic operations for the stack are “push” and “Pop”.	The basic operations for a queue are “enqueue” and “dequeue”.
We can do all operations on the stack by maintaining only one pointer to access the top of the stack.	In queues, we need to maintain two pointers, one to access the front of the queue and the second one to access the rear of the queue.
The stack is mostly used to solve recursive problems.	Queues are used to solve problems related to ordered processing.
Applications Of Queue
Let us discuss the various applications of the queue data structure below.

The queue data structure is used in various CPU and disk scheduling. Here we have multiple tasks requiring CPU or disk at the same time. The CPU or disk time is scheduled for each task using a queue.
The queue can also be used for print spooling wherein the number of print jobs is placed in a queue.
Handling of interrupts in real-time systems is done by using a queue data structure. The interrupts are handled in the order they arrive.
Breadth-first search in which the neighboring nodes of a tree are traversed before moving on to next level uses a queue for implementation.
Call center phone systems use queues to hold the calls until they are answered by the service representatives.
In general, we can say that the queue data structure is used whenever we require the resources or items to be serviced in the order they arrive i.e. First in, First Out.

Suggested reading =>> Queue in Python

Conclusion
The queue is a FIFO (First In, First Out) data structure that is mostly used in resources where scheduling is required. It has two pointers rear and front at two ends and these are used to insert an element and remove an element to/from the queue respectively.

In our next tutorial, we will learn about some of the extensions of the queue like priority queue and circular queue.