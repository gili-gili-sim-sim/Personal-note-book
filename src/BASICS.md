* **SKELETON OF C++ PROGRAMS :**
```c++ 
#include <iostream> 
int main() {
     std::cout << "Hello World" << std::endl;
     std::cout << "Hello World" << "\n";
     return 0;
 }
 // << is called as "p ut to"
```


* **TAKING INPUT AND PRINTING OUTPUT :**
```c++
#include<bits/stdc++.h> // /includes every library for C++
using namespace std; // uses std for every function like cin and cout
int main(){
    int x,y;
    cout << "Enter two numbers : ";
    cin >> x >> y;
    cout << "Value of x is : " << x << "\n" << "Value of y is : " << y;
    return 0;
}
```


* **CONDITONAL STATEMENTS**
	* **if else and else if**
```c++
#include<iostream>
using namespace std;
int main(){
    int umar;
    cout<< "Umar daalo: ";
    cin>> umar;
    if (umar>=18){
        cout<< "Bade ho gye";
    }
    else if(umar>15 && umar<18){
        cout<< "kam samay bacha hai";
    }
    else{
        cout<< "abhi time hai";
    }
    return 0;
}
```

* **Switch Case**
```c++
#include<iostream>
using namespace std;
int main(){
    int x;
    cout<< "Enter a number: ";
    cin>> x;
    switch(x){
        case 1: cout<< "Monday"; break;
        case 2: cout<< "Tuesday"; break;
        case 3: cout<< "Wednesay"; break;
        case 4: cout<< "Thursday"; break;
        case 5: cout<< "Friday"; break;
        case 6: cout<< "Saturday"; break;
        case 7: cout<< "Sunday"; break;
        default: cout<< "Invalid";
    return 0;
    }
}
```

* **ITERATIONS: for , while, do while loops**
```cpp
#include<iostream>
using namespace std;
int main(){
    for (int i=0 ; i<5 ; i++){
        cout<< "Gadhe" << "\n";
    }
    cout<< "\n";

    int j=0;
    while ( j<5 ){
        cout<< "pagal" << "\n";
        j++;
    }
    cout<< "\n";

    int k=0;
    do{              // condition is executed atleast once
        cout<< "Idiot" << "\n";
        k++;
    }while (k<5); // first executes then checks
}
```



* **FUNCTIONS**

* Non-Parameterised
```c++
/* Non-Parameterised */ // doesn't need arguments to work 
#include<iostream>
using namespace std;
void greetings(){
    cout<< "Hello there";
}
int main(){
    greetings();
    return 0;
}

```

* **Parameterised 
```cpp
/* Parameterised*/ // takes arguments to work on or work with
#include<iostream>
using namespace std;
void greetings(string str){
    cout<< str;
}
int main(){
    string str;
    cout<< "Enter what to greet : ";
    getline(cin,str);
    greetings(str);
    return 0;
}
```

*  **return type 
```cpp
/* return Functions */ // they return something maybe anything like char,string, vector,pointer etc
#include<iostream>
using namespace std;
int goat(int x,int y,int z){ // returns an integer
    if (x>y && x>z) return x;
    else if (y>x && y>z) return y;
    else return z;
}
int main(){
   int x,y,z;
    cout<< "Enter 3 numbers: ";
    cin>> x >> y >> z ;
    cout<< goat(x,y,z);
    return 0;
}
```



