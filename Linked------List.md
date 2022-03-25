![image](https://user-images.githubusercontent.com/43105907/160098635-b97c2874-d61d-4331-bc77-28328fab39fe.png)
![image](https://user-images.githubusercontent.com/43105907/160098672-86010500-58c5-4034-ac24-47c56b20d432.png)

![image](https://user-images.githubusercontent.com/43105907/160098715-aad44ac0-7fb8-436f-b7ff-4eb70eecf717.png)

![image](https://user-images.githubusercontent.com/43105907/160098758-fbeabad8-9131-4440-b990-c56574a74754.png)

![image](https://user-images.githubusercontent.com/43105907/160098807-5c748199-b7ff-4af5-b029-1504aee52a26.png)

![image](https://user-images.githubusercontent.com/43105907/160098850-49f52986-812d-49cc-b2e9-67e2886e3377.png)

![image](https://user-images.githubusercontent.com/43105907/160098896-15448106-456d-4f21-99f6-e9434e658636.png)

![image](https://user-images.githubusercontent.com/43105907/160098949-8ff34178-8801-45b8-89c1-8f8ab88a8704.png)

![image](https://user-images.githubusercontent.com/43105907/160098991-1baa1dae-0fdb-48bb-9008-4e4ac4613b25.png)
![image](https://user-images.githubusercontent.com/43105907/160099023-b9435845-b61b-4990-ad6a-39cefac10c07.png)

![image](https://user-images.githubusercontent.com/43105907/160099064-e634100e-93e7-43ad-8d27-8145e29bf656.png)

![image](https://user-images.githubusercontent.com/43105907/160099112-77412992-c3cd-410a-9f8f-2acc573834f2.png)

Sample Linked List Implementation
Example

#include<stdio.h>
#include<stdlib.h>

int main()
{
  //node structure
  struct node
  {
      int data;
      struct node *next;
  };

  //declaring nodes
  struct node *head,*middle,*last;

  //allocating memory for each node
  head   = malloc(sizeof(struct node));
  middle = malloc(sizeof(struct node));
  last   = malloc(sizeof(struct node));

  //assigning values to each node
  head->data   = 10;
  middle->data = 20;
  last->data   = 30;

  //connecting each nodes. head->middle->last
  head->next   = middle;
  middle->next = last;
  last->next   = NULL;

  //temp is a reference for head pointer.
  struct node *temp = head;

  //till the node becomes null, printing each nodes data
  while(temp != NULL)
  {
      printf("%d->",temp->data);
      temp = temp->next;
  }
  printf("NULL");

  return 0;
}
