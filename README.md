EXP NO 26: C PROGRAM TO DISPLAY STACK ELEMENTS USING LINKED LIST.

Aim: 

To write a C program to display stack elements using linked list.

Algorithm:

Define a structure Node with two members: data to store the integer value and next to point to the next node in the linked list.
Declare a global variable head representing the starting node of the linked list.
Define a function display to print the elements of the linked list.
Declare a pointer p and initialize it with the head of the linked list.
Use a while loop to traverse the linked list:
Print the data of the current node.
Move to the next node using the next pointer.

Program:

    struct Node
    {
    int data;
    struct Node *next;
    }*head;
    void display()
    {
    struct Node *p; 
    p=head;
    while(p!=NULL)
    {
        printf("%d\n",p->data);
        p=p->next;
        
    }
    }
    
Output:

<img width="334" height="426" alt="image" src="https://github.com/user-attachments/assets/9911ba80-b240-4c47-b872-beeb25ff9873" />

Result:

Thus, the program to display stack elements using linked list is verified successfully.

EXP.NO 27: C PROGRAM TO POP AN ELEMENT FROM THE GIVEN STACK USING LINKED LIST.

Aim: 

To write a C program to pop an element from the given stack using liked list.

Algorithm:

Check for Empty Stack
If head is equal to NULL, Print "Stack is empty."
Else Proceed to the next step.
Set head to point to the next node in the stack.

Program:

    struct Node
    {
    int data;
    struct Node *next;
    }*head; 
    void pop()
    {
    if(head==NULL)
    {
        printf("stack is empty");        
    }
    else
    {
        head=head->next;    
    }
    }
    
Output:

<img width="1000" height="702" alt="image" src="https://github.com/user-attachments/assets/c81f46a2-6bf0-4c7b-9870-b5c15de4358b" />

Result: 

Thus, the program to pop an element from the given stack using liked list is verified successfully.

EXP NO:28 C PROGRAM TO DISPLAY QUEUE ELEMENTS USING LINKED LIST. 

Aim:

To write a C program to display queue elements using linked list. 

Algorithm:

Check if Queue is Empty
Display Queue Elements
Print the data of the current node pointed to by front
Update front to point to the next node.
End the display function.

Program:

    struct Node
    {
    char data;
    struct Node *next;
    }*front=NULL,*rear=NULL;
    void display()
    {
    if(front==NULL)
    {
        printf("queue is empty");        
    }
    else
    {
        printf("queue elements:\n");
        while(front!=NULL)
        {
            printf("%c\n",front->data);
            front=front->next;      
        }   
    }
    }
    
Output:

<img width="615" height="655" alt="image" src="https://github.com/user-attachments/assets/53cf1e0b-2d03-474b-8c19-ed493dea5fb2" />

Result: 

Thus, the program to display queue elements using linked list is verified successfully.

EXP NO:29 C PROGRAM TO INSERT ELEMENTS IN QUEUE USING LINKED LIST

Aim: 

To write a C program to insert elements in queue using linked list

Algorithm:

Allocate Memory for New Node
Set Data and Next Pointer
Check if Queue is Empty
Set both front and rear to point to the new node p.
Set the next pointer of the current rear to point to the new node p.
End of Enqueue Operation

Program:

    struct Node
    {
    int data;
    struct Node *next;
    }*front=NULL,*rear=NULL;
    void enqueue(int data)
    {
    struct Node *p=(struct Node*)malloc(sizeof(struct Node));
    p->data=data;
    p->next=NULL;
    if(front==NULL)
    {
       front=rear=p;   
    }
    else
    {
       rear->next=p; 
       rear=p;  
    }
    }
    
Output:

<img width="625" height="659" alt="image" src="https://github.com/user-attachments/assets/1ab5b28f-c49a-4466-ae54-68f41ebad676" />

Result: 

Thus, the program to insert elements in queue using linked list is verified successfully.

EXP NO:30 C FUNCTION TO FIND THE PEEK OF QUEUE USING LINKED LIST.

Aim:

The aim of this function is to retrieve the "peek" (the front element) of a queue implemented using a linked list

Algorithm:

start
Check if the queue is empty: o 
If the queue is empty (i.e., the front pointer is NULL), return an error or a message indicating that the queue is empty.
Access the front element: o 
If the queue is not empty, return the data stored in the front node of the linked list (i.e., the element at the head of the queue).
stop

Program:

    struct Node
    {
    char data;
    struct Node *next;
    }*front=NULL,*rear=NULL;
    void peek()
    {
    printf("%c",front->data);
    }
    
Output:

<img width="681" height="902" alt="image" src="https://github.com/user-attachments/assets/b24463a0-3649-4b30-81fa-3239ce3ee21f" />

Result:

Thus, the program to retrieve the "peek" (the front element) of a queue implemented using a linked list is verified successfully.
