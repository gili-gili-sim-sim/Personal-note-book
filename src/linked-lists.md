-> stores data in non-contagious memory blocks
-> hence, needs links between these memory blocks to access data
-> cannot randomly access any node 
-> provides more flexibility to grow and shrink the list as needed

#### Creating a Linked List:

1) **DECLARING A NODE TYPE :**
```c
struct node{
	int value;  // data stored in the node
	struct node *next; // pointer to next node
};
```
==IMPORTANT== when we have members like next (which points to same kind of structure)
we're required to use structure tag , without it there will be no way 
??-> can we not achieve this by using typedef | | we can but 
```c
typedef struct Node{  // we need to specify the name of structure here
    int value;
    struct Node *next;
}Node; // as well as here

struct node { // same shit as above 
		int value;
		struct node *next;
	};
typedef struct node Node;
	
Node *second={6,NULL};  // cleaner node declarations
Node *first={6,&second};
```


2) **CREATING A NODE :**

-> can be done statically as well as dynamically , static declaration can only survive until function execution , which means we can create nodes in a function as they will vanish as the function completes execution
-> dynamic declaration solves this and it requires two steps namely :
* allocate memory for the node
* store data in the node
```c
struct node{    // node type declaration
	int value;  // data stored in the node
	struct node *next; // pointer to next node
};

// Static - LIMITED
void static_example() {
    struct node node1, node2, node3;  // Only 3 nodes, fixed
    // These disappear when function ends!
}

// Dynamic - FLEXIBLE
struct node* create_node(int value) {
    struct node *new_node = malloc(sizeof(struct node));
    new_node->value = value;
    new_node->next = NULL;
    return new_node; // Node survives function return , returned pointer
}
```


2) **CREATING A LINKED_LIST USING CUSTOM CONSTRUCTOR :**
```c
#include<stdio.h>
#include<stdlib.h>
typedef struct node{ // global node type declaration
    int val;
    struct node *next;
}Node;

// global declaration to store head & tail for a linked_list
typedef struct{  
    Node *head;
    Node *tail;
}Link_list;

//definition of the constructor
Link_list* List_constructor(){
    Link_list *chain=malloc(sizeof(Link_list));
    chain->head = NULL;
    chain->tail = NULL;
    
    int n;
    printf("Enter a series of numbers and add ""-999"" to terminate : ");
    while(scanf("%d",&n) && n!=-999){ // to terminate loop 

        //creating node first
        Node *new_node=malloc(sizeof(Node));
        new_node->val = n;
        new_node-> next = NULL;
        
        // checking and updating head & tail of the list
        if (chain->head == NULL){ // if list was empty
            chain->head=new_node;
            chain->tail=new_node;
        }
        else{
            chain->tail->next=new_node; // if list has some nodes , we need to update the next member of it
            chain->tail = new_node;
        }
    } 

    return chain;
}

int main(){
   
    Link_list *l = List_constructor(); 

    Node *curr = l->head;
    while (curr!=NULL){
        printf("%d ",curr->val);
        curr=curr->next;
    }
}
```




3) **INSERTING A NODE :**

* ==**At Beginning :**==
![Adding to head](assets/add_to_head.png)
	-> first , we update new_node->next=first ; ,where first is pointing to the first element of the list
	-> second, we update first=new_node ; ,this way first now points to the new inserted node , hence new_node now became the head of the list
```c
typedef struct node{ // global node type declaration
    int val;
    struct node *next;
}Node;

// global declaration to store head & tail for a linked_list
typedef struct{  
    Node *head;
    Node *tail;
}Link_list;

void add_beginning(Link_list*l , int x){
    Node *new_node=malloc(sizeof(Node));
    new_node->val = x;
    new_node->next = l->head;
    l->head=new_node;
}
```


* ==**At the End :**==
-> we can add node at the end either by going all the way to the back everytime or
-> keep track of the end node and add new_node after it 
```c
typedef struct node{ // global node type declaration
    int val;
    struct node *next;
}Node;

// global declaration to store head & tail for a linked_list
typedef struct{  
    Node *head;
    Node *tail;
}Link_list;

void add_end(Link_list *l , int x){
    Node *new_node=malloc(sizeof(Node));
    new_node->val=x;
    new_node->next=NULL;
    l->tail->next=new_node;
    l->tail=new_node;
}
```

* ==**In the Middle :**==
-> when we need to add an element in the middle , we need to redirect the link as shown
```c
typedef struct node{ // global node type declaration
    int val;
    struct node *next;
}Node;

// global declaration to store head & tail for a linked_list
typedef struct{  
    Node *head;
    Node *tail;
}Link_list;


void add_middle(Link_list*l,int pos , int x){
    Node *new_node=malloc(sizeof(Node));
    Node *List_node = l->head;
    // finding the wanted_node
    if (pos == 0) add_beginning(l,x);
    for (int i=0 ; i<pos; i++){
	    if (List_node == NULL) printf("Out of bound !!");
        List_node=List_node->next;
    }
    new_node->val=x;
    new_node->next=List_node->next;
    List_node->next=new_node;
    }
```


4) **SEARCHING IN A LINKED LIST :**
```c
Node* search(Link_list *l , int x){
    for (Node *curr=l->head ; curr!=NULL ; curr=curr->next){
        if (curr->val == x) return curr;
    }
}
```






