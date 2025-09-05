==**DETERMINE IF THE ANY TWO SNOWFLAKES ARE IDENTICAL**==
snowflake is a row of 6 integers representing it's arm-lengths 
**Conditions ::**
* number of snowflakes range from 1 to 100,000
* integer(arm-length) range from 0 to 10,000,000
* Time limit : 1 sec

**First lets work on single integer rather than 6 ::**

-> To check if any two integers are identical in a 1-D array 
```c
// My approach
#include<stdio.h>
	int main(){
	int n,twin=0 ;
	printf("enter no. of integers: ");
	scanf("%d",&n);
	int array[n];
	for (int i=0 ; i<n ;i++){
		printf("enter element %d :",i);
		scanf("%d",&array[i]);
	}
	for (int j=0 ; j<n ; j++){
		for (int k=0;k<n;k++){
			if (k==j)
				continue;
			if (array[k]==array[j])
				twin+=1;
			if (twin>=1)
				break;
		}
	}
	if (twin==0)
		printf("no twin found");
	else{
		printf("twin found");
	}
	return 0;
}


// Book's approach
void identify_identical(int values[], int n) {
int i, j;
for (i = 0; i < n; i++) {
	for (j = i+1; j < n; j++) {
		if (values[i] == values[j]) {
			printf("Twin integers found.\n");
			return;
}
	}
		}
	printf("No two integers are alike.\n");
}
// this reduces the no. of comparisons by half
```

**HOW DO WE SAY TWO SNOWFLAKES ARE IDENTICAL ??**
-> if they have the same cyclic order 
*but what do i mean by that??*

* if on moving right from a certain element we encounter same digits
![[cyclic_order_right.png]]

* similarly, if on moving left from a certain element we encounter the same digits
![[cyclic_order_left.png]]

==**How do i code this ??**==

**First create a function for checking to the right**
*we encounter a problem::  how do i wrap around the snowflake?*
```c
int identical_right(int snow1[], int snow2[], int start){
	int offset,snow2_index;
	for (offset=0 ; offset < 6 ; offset++){
		snow2_index=offset+start;
		if (snow2_index >=6)
			snow2_index-=6;
			if (snow1[offset] != snow2[snow2_index])
				return 0;
	}
	return 1;
}
```
this function returns 1 if the two snowflakes are identical
but there's a better way to wrap around 
```c
int identical_right(int snow1[], int snow2[], int start){
	int offset;
	for (offset=0 ; offset < 6 ; offset++){
		if (snow1[offset] != snow2[(offset+start)%6])
			return 0;
	}
	return 1;
}
```
this works bcoz 0%6=0 and 6%6=0 , 1%6=1 and 7%6=1

**Now For checking to the left**
