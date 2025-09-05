- * ==**WHAT IS A STRUCTURE?**==
  -> It's a user defined datatype which allows to store non-homogeneous data
  -> it works like  a template .
  * ==**HOW IS IT DIFFERENT FROM AN ARRAY?**==
  -> non-homogeneous data entry
  -> members of a structure can be accessed by their names not their position
  
  
  
  * ==**DECLARING A STRUCTURE VARIABLE**== 
  ```c
  struct{
     int number;
     char name{Name_len + 1};
     int on_hand ;
  }part1 , part2 ;
  
  struct{
      char name [NAME LEN+1]; 
      int number; 
      char gender; 
  } employee1, employee2;
  ```
  -> here, part1 & part2 and employee1 & employee2 are the structure variables
  
  -> The number and name members in the part1 and part2 structures don't conflict with the number and name members in employeel and employee2.
  
  
  
  * ==**INITIALIZING STRUCTURE VARIABLES**==
  ```c
  struct{
     int number;
     char name{Name_len + 1};
     int on_hand ;
  }part1={528,"Disk",10} , 
  part2={914,"Printer",5};
  ```
  -> The values in the initializer must appear in the same order as the members of the structure
  
  ```c
  struct{
     int number;
     char name{Name_len + 1};
     int on_hand ;
  }part1={.number=528,"Disk",10} , 
  part2={.name="Printer",914,5};
  ```
  
  -> if we give designator , then the order in which we give the values  doesn't matter ( when designator is given for all the values)
  
  -> if a designator is missed for a data entry , the designator preceeding the data entry should preceed it in the structure template as well
  
  *after encountering .number designator , it tries to add "disk" in the member that occurs after the number member in the structure template*
  
   ```c
   #include <stdio.h>
  
  int main(){
  struct{
      int number;
      char name[52];
  	int on_hand;
  } 
  part1={.number=23,"yash",10};
  printf("%d\n",part1.on_hand);
  printf("%s\n",part1.name);
  return 0;
  }```
  ==**TAKEAWAY**== To initialize a string after declaration , simple assignment ( part1.name="Yash" ) doesn't work 
  *we need to use strcpy() i.e. strcpy(part1.name , "Yash");*
  
  
  
  
  * ==**OPERATIONS**==
   ```c
   #include <stdio.h>
  
  int main(){
  struct{
      int number;
      char name[52];
  	int on_hand;
  } 
  part1={.number=23,"yash",10};
  printf("%d\n",part1.on_hand);
  printf("%s\n",part1.name);
  return 0;
  }```
  
  here, part1.on_hand and part1.name retrieves the data their particular members have stored 
  
  -> another imp operation is : part2 = part1 , i.e. we can copy the entire data in structure variable part 1 into part 2 
  
  *==TAKEAWAY==  from this is that in C we cannot directly copy arrays , but by storing them in a structure we can do that easily*
  ```c
  struct { int a [10]; } a1, a2; 
  a1= a2; // legal, as a1 and a2 are structure variables
  ```
  
  -> the '=' operator can be used only with compatible types of structure
  
  
  * ==**BUT WHAT ARE COMPATIBLE TYPES OF STRUCTURE??**==
  
  1- " if the variables are declared at the same time "
  ```c
  struct{
     int number;
     char name{Name_len + 1};
     int on_hand ;
  }part1 , part2 ;
  ```
  here part1 and part2 are of same type, hence compatible
  
  ```c
  struct{
     int number;
     char name{Name_len + 1};
     int on_hand ;
  }part1;
  
  struct{
     int number;
     char name{Name_len + 1};
     int on_hand ;
  } part2 ;
  ```
  now here part1 and part2 are not of same type, hence non-compatible
  
  2- " structure variables of same name " 
  *a name given to a structure represents a type of structure*
  There are two ways to give name to a structure:
  * ==using structure tag== #Structure_tag
  ```c
  struct parts {
     int number;
     char name{Name_len + 1};
     int on_hand ;
  }part1;
  ```
  now this represents that part1 is of type "struct parts" ( remember parts is not the type name of the structure , it's just a tag given to it ), and hence the copy operation will be valid on all the variables of type struct parts no matter if they are initialized separately in the code
  -> but while initializing variables we can't drop the "struct" i.e. variables are declared as " struct parts part1,part2 ; "
  
  * ==using typedef== #typedef_name_for_structure
  ```c
  typedef struct {
     int number;
     char name{Name_len + 1};
     int on_hand ;
  }parts ;
  
  parts part1;
  // something something
  parts part2;
  ```
  now we can use "parts" as a built in datatype to declare variables( here parts is the typedef name of the structure , so we cannot use "struct parts" now to declare variables )
  
  also since both part1 and part2 are of type parts , they are compatible no matter where they are declared
  
  * ==**STRUCTURES AS ARGUMENTS AND RETURN VALUES**==
  
  ```c
  #include <stdio.h>
  struct parts {
  	int number;
  	char name[26];
  	int on_hand ;
  };
  void func (struct parts p){
  	printf("Part number : %d\n",p.number);
  	printf("Part name : %s\n", p.name);
  	printf("Part number : %d\n",p.on_hand);
  }
  int main(){
  	struct parts part1 = {10,"motor",15};
  	func(part1);
  	return 0;
  }
  ```
  
  ```c
  #include <stdio.h>
  #include <string.h>
  struct parts {
  	int number;
  	char name[26];
  	int on_hand;
  }part1;
  
  struct parts build_part(int number , char name[26] , int on_hand){
  struct parts p;
  	p.number = number;
  	strcpy(p.name , name);
  	p.on_hand= on_hand;
  	return p;
  }
  
  int main(){
  	int number = 10;
  	char name[26]="Carborator";
  	int on_hand=26;
  	part1=build_part(number,name,on_hand);
  	printf("%d %s %d\n",part1.number,part1.name,part1.on_hand);
  }
  ```
  -> ==TAKEAWAY from this program==
  * part1 is declared globally
  * p is local to build_part()
  * part1=build_part(number,name,on_hand); 
    *this line shows we can copy structure variables directly*
  * whenever we need to assign a string to a member of the structure we use strcpy()
  
  
  ==IMPORTANT==
  -> passing a structure as argument or returning it requires to make a copy of the entire structure , which is very resource intensive
  -> so it is advised to pass a pointer to a structure as argumnet and also return a pointer to the structure 
  here,s the same program using pointers 
  ```c
  #include <stdio.h>
  #include <string.h>
  struct parts {
  	int number;
  	char name[26];
  	int on_hand;
  }part1;
  
  struct parts *build_part(int number , char name[26] , int on_hand){
  struct parts p;
  	p.number = number;
  	strcpy(p.name , name);
  	p.on_hand= on_hand;
  	struct parts *p1 = &p;
  	return p1;
  }
  
  int main(){
  	int number = 10;
  	char name[26]="Carborator";
  	int on_hand=26;
  	part1=*build_part(number,name,on_hand);
  	printf("%d %s %d\n",part1.number,part1.name,part1.on_hand);
  }
  ```
  
  ==**COMPOUND LITERALS**==
  ```c
  struct parts {
  	int number;
  	char name[26];
  	int on_hand ;
  }part1;
  
  struct parts part1={10,"motor",15};
  part1=(struct parts) {10,"motor",15}; // (struct parts) is the compound literal
  ```
  first line redeclares part1 before initializing it 
  whereas, second line just assigns value to part1 which was declared earlier
  
  
  ==**NESTED ARRAYS & STRUCTURES**==
  
  **Nested Structures**
  * we can use a structure as a member of another structure 
  ```c
  struct person_name{
  	char first [15];
  	char middle [7];
  	char last [20];
  };
  
  struct student {
  	struct person_name name;
  	int id , age ;
  	char gender;
  } std1,std2;
  
  // to display the name of any student 
  printf("%s",std1.name.first);
  ```
  
  **Array of Structures**
  ```c
  #include <stdio.h>
  #include <string.h>
  int main(){
  	struct code{
  		char country[10];
  		int number;
  	};
  	struct code database[]={
  		{"Japan",81} , {"India",91} ,
  		"UK",[2].number=44, "America",1 ,
  		{"Monaco"},[4].number=377
  		// some invalid initializing techniques
  		// strcpy([2].country,"UK"),44 , 
  		// {"UK"},{database[2].number=44}
  		// {"UK"},{[2].number=21}
  		
  	};
  	printf("%s %d\n",database[2].country , database[2].number);
  	printf("%s %d\n",database[3].country,database[3].number);
  	printf("%s %d\n",database[4].country,database[4].number);
  }
  ```
  
  * **Using a pointer as a member in structure while storing data in an array and accessing it**
  ```c
  #include <stdio.h>
  int main(){
  	struct code{
  		char *country;
  		int number;
  	};
  	struct code database[]={
  		{"Japan",18} , {"India",91} ,
  		{"UK",44}, {"America",1} ,
  		{"Monaco",377},{"France",33}	
  	};
  	printf("%s %d\n",database[2].country , database[2].number);
  	printf("%s %d\n",database[3].country,database[3].number);
  	printf("%s %d\n",database[4].country,database[4].number);
  }
  ```
  here, the pointer stores the memory address of first character of the string on that index 
  Memory Address:  1000  1001  1002  1003  1004  1005
  Content:                    'J'       'a'      'p'       'a'       'n'     '\0'  
  Country here just stores 1000






  ==**Important**== **Then how does it prints the entire string ??**
  key is to understand how printf() works with %s :
  it starts reading from the memory address given by the pointer and reads until it encounters the null ("\0") character, this works bcoz strings are stores in a contiguous memory location
  
  **How are these two different**
  ```c
  char *country; // pointer to a single string 
  char *country[2]; // array of pointers pointing to two strings at the same index 
  
  #include <stdio.h>
  int main(){
  	struct code{
  		char *country[2];
  		int number;
  	};
  	struct code database[]={
  		{{"Japan","Nippon"},81} , {{"India","Bharat"},91} ,	
  	};
  	printf("%s %s",database[0].country[0],database[0].country[1]);
  }
  ```

==**MAINTAINING A DATABASE**==
**operation codes ::** i == insert , s == search , u == update , p == print , q == quit


