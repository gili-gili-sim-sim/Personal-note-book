* **int
* **float
* **double
* **long long
* **string
```cpp
// int , long long , float , double 
#include<iostream>
#include<string>
using namespace std;
int main(){
    int x =5;
    long int y=86724866;
    float s= 3.14;
    double t = 56.474537375;;
    string s1;
    cin >> s1 ; 
    cout << x <<"\n"<< y <<"\n"<< s <<"\n"<< t <<"\n" ;
    cout << s1 <<"\n";
}

// string and it's IO techniques
#include<iostream>
#include<string>
using namespace std;
int main(){
    string s1,line;
    cout << "Enter string: ";
    cin >> s1 ; // this takes string until white spaces 
    cout << s1 <<"\n";

    cin.ignore(); // to ignore the remaining input flush 
    // this is necessary only when we are mixing cin<< and getline(cin, ) 

    cout << "Enter line :";
    getline (cin,line); // takes complete line     
    cout << line <<"\n";

    char ch='r'; // character in single quotes
    cout << "Character is : " << ch ;
}
```


* **Arrays
```cpp
// Array
#include<iostream>
using namespace std;
int main(){
    int list[5];
    for (int i=0 ; i<5 ; i++){
        cout<< "Enter element " << i+1 << ":";
        cin>> list[i];
    }

    cin>> list[0] >> list[1] >> list[2] ; // mutiple input in single line 
    
    for (int i=0 ; i<5 ;i++){
        cout<< "element " << i+1 << " is :" << list[i] <<"\n";  
    }
    return 0;
}

// Multi-Dimensional Array
#include<iostream>
using namespace std;
int main(){
	int list[4][3],n;  // arrays of 4 rows and 3 columns
	for (int i=0 ; i<4 ; i++){
		for (int j=0 ; j<3 ; j++){
			cout<< "Enter element["<<i+1<<"]["<<j+1<<"]: ";
			cin>> list[i][j];
		}
	}
	for (int i=0 ; i<4 ; i++){
		for (int j=0 ; j<3 ; j++){
			cout<< "element["<<i+1<<"]["<<j+1<<"]: " << list[i][j];	
		}
	}
	return 0;
}