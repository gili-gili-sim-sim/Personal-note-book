A pointer is a variable that just stores the memory address ==of a== variable 
```c
#include <stdio.h>
int main(){
	int n = 5;
    int *ptr = &n; // ptr is a pointer that points to objects of integer datatype
	printf("%d",*ptr); // printing using dereference/indirection '*' operator
}
```
> [!info]- Can a pointer point to itself?
> Yes, a pointer can point to itself in C.
> 
> When a pointer points to itself, dereferencing it gives you the address stored in the pointer (which is its own address). Here's a complete example:
> 
> ```c
> #include <stdio.h>
> 
> int main() {
>     int *ptr = &ptr;
>     
>     printf("Address of ptr: %p\n", (void*)&ptr);
>     printf("Value of ptr: %p\n", (void*)ptr);
>     printf("Value at *ptr: %p\n", (void*)*ptr);
> 	
>     // All three print the same address
>     // (void*) cast strips off the type info from the address
>     return 0;
> }
> ```

==**The Two Operators**==
-> & :: Address operator : Gives the address of the object/variable
-> * :: indirection operator : To access the value in the memory location the pointer points to


==**Important**==
-> Since a variable may occupy one or more **bytes**, pointers allow us to access multiple **bytes** (the span) depending upon the pointer type. 
_**For example:**_ an integer occupies 4 **bytes** (addresses 2001-2004), but a pointer to an integer stores only the **address** of the first byte (2001). However, since it's an `int*` pointer, dereferencing it reads all four **bytes** and interprets them as a complete integer value.
(assuming byte is the smallest addressable unit and each byte has a unique memory address/memory block allocated in the implementation.)

-> ==**we can use "const" keyword to protect the variable**== 
```c
void func( const int *p){
	*p = 0 ; // this gives error as p is a pointer to a constant integer 
	// we cannot chnage the value it points to but pointer itself can be changed
	p = &j; // this does not give error
}

void func(  int * const p){
	*p = 0 ; // this does not give error as p itself is being protected 
	// we can the value of variable it points to but not the pointer itself
	p = &j ; // this gives error as p cannot be changed 
}

```
==**K3B::** Can we have a pointer to a function as well ??==

==**POINTER ARITHEMATIC**==
![[Screenshot 2025-07-11 104803.png]]


![[Screenshot 2025-07-13 143348.png]]

==**Comparing Pointers**==





To distinguish between incrementing deferenced value (\*p) or the pointer
For preincrement it's easy-==Note what is written on the left of p==

**\*(++p)** --> Increment pointer 
**++(\*p)** --> Increment deferenced value

For post-increment -If brackets present - it's easy to differentiate
(\*p)++ --> Increment deferenced value
\*(p++) --> Increment pointer

(\*p)++ requires brackets 
Without brackets \*p++ is the same as \*(p++)









