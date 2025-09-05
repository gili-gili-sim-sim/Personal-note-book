**STANDARD TEMPLATE LIBRARY**

we have four things 
* ALGORITHMS
* CONTAINERS
* FUNCTIONS
* ITERATORS

Let's start with

* **PAIRS ::**

```cpp
//? Pairs (part of utility library)
#include<iostream>
using namespace std;
int main(){
    pair<int,int> p;
    p={1,3};
    cout<< p.first <<" "<< p.second <<"\n";

    pair<int,char> q={1,'g'};
    cout<< q.first <<" "<< q.second <<"\n";

    pair<string,pair<char,int>> r={"top",{'g',1}};
    cout<< r.first <<" "<< r.second.first <<" "<< r.second.second <<"\n";

    pair<int,string> arr[]={{1,"Anakin"},{2,"ObiWan"},{3,"Luke"}};
    cout<< arr[1].second <<" "<< arr[0].second <<"\n";

    return 0;
}
```


### **1.)CONTAINERS

######  **VECTORS :**

-> These store data in a very similar fashion as arrays , the difference is vectors are mutable and hence can be changed in place 
-> we can add or remove elements from it at any point in the program 
-> ==**They have Random Access Iterators**==

* **Declare and initialize a vector :** 
```cpp
// stores data like an array but can be changed in-place easily 
#include<bits/stdc++.h>
using namespace std;
int main(){

    vector<int> v={1,2,3,4,5,6}; // <int> determines the datatype 
    v.push_back(7); // adds element to the back of a vector
    v.emplace_back(8); // more efficient and faster
    for (int i=0 ; i<v.size(); i++){ // .size() returns no. of elements 
        cout<< v[i]<<" ";
    }
    cout<<"\n";
    
    vector<pair<int,int>> w ; // <<pair<int,int>> determines the datatype 
    w.push_back({4,5}); // needs a already constructed object to pass
    w.emplace_back(8,9); // constructs the object in place as per datatype
    for (int i=0 ; i<w.size(); i++){
        cout<< w[i].first<<" "<< w[i].second <<"\n";
    }
    cout<<"\n";

	vector<string> w={"Yash","Ishaan"};
    w.emplace_back("Jamal",3); // creates a string with first 3 char of "Jamal"
    for (auto i : w) cout<< i <<" "; // Yash Ishaan Jam
    cout<<"\n";
    
    vector<int> x(5,100); // creates a vector of size 5 with 100 as every element

    vector<int> y(6); // initializes with every element as 0

    vector<int> v1(5,20);
    vector<int> v2(v1); // creates a exact copy of v1 in v2 
```

==Important Key differences between push_back() and emplace_back() ::==
-> push_back() needs a already constructed element to move in the vector 
-> it may involve temporary variables as it make a copy to move in vector

->emplace_back() constructs the element directly in place i.e. in the memory address of vector index
->it does not involve temporary variables as it constructs directly in place 

* **Iterators for vectors :**
```cpp
//* Iterators for vectors
    vector<int> vec={1,2,3,4,5,6};
    vector<int>::iterator i=vec.begin(); // .begin() makes i point to the first element of vec
    cout<< *i <<"\n";
    cout<< *(i+2) <<"\n"; // same as pointer arithematic
    cout<< (*i)+8 <<"\n"; // increments the dereferenced value

    vector<int>::iterator x=vec.end(); // .end() makes x point to the memory location right after the last element of vec
    vector<int>::reverse_iterator y=vec.rend(); // .rend() makes y point to the memory location right before the first element of vec
    vector<int>::reverse_iterator z=vec.rbegin(); // .rbegin() makes z point to the memory location of last element of vec 
// and doing k++ actually moves it backwards meaning it will now be pointing to second last element 
    cout<< vec.back() <<"\n"; // returns the last element in the vector
```

* **Accessing Elements :**
```cpp
    //* Accessing vector elements
    for (auto i = vec.begin() ; i != vec.end() ; i++){
        cout<< *i <<" ";
    }

    for (auto i : vec){  
        cout<< i <<"\n";
    }
```

* **Removing Elements :**
-> ==important ::== erase() is very slow and hence should never be used in loops as it may cause TLE error
```cpp
    //* Erasing elements
    vector<int> vec={1,2,3,4,5,6};
    vec.erase(vec.begin()+1); // removes the given memory
    vec.erase(vec.begin()+1,vec.begin()+3); // remove the range of given memory 
    // .erase(start , end) it removes the elements 
```

* **Inserting Elements :**
```cpp
    //* Inserting Elements
    vector<int> vec={1,2,3,4,5,6};
    vec.insert(vec.begin()+2,600); // .insert(where , what)
    vec.insert(vec.begin()+1,3,100);// .insert(where , how many , what)

    vector<int> v1={11,22,33};
    vector<int> v2={10,20,30};
    v1.insert(v2.begin()+1 ,v2.begin(),v2.end()); // inserts v2 in v1 at index 1
    // .insert(where to insert , begin ref , end ref of element one after
```

* **Some more functions of vectors :**
```cpp
    //* some more vector functions
    vector<int> v={1,2,3,4,5,6,7,8,9};

    v.size(); // returns no. of elements : 9

    v.pop_back(); //removes last element , does not return the popped element

    v1.swap(v2); // swaps the two vectors 

    v.clear(); // erases the entire vector

    v.empty(); // return True if vector is empty , else returns False
```


######  **LISTS :**
-> similar to vectors but they also provide front operations
```cpp
#include<bits/stdc++.h>
using namespace std;
int main(){
    list<int> l={11,22,33};
    l.push_back(2); // {11,22,33,2}
    l.emplace_back(5); // {11,22,33,2,5}

    l.push_front(6); // {6,11,22,33,2,5}
    l.emplace_front(8); // (8,6,11,22,33,2,5)

    // rest functions are similar to vector 
    // begin,end,rbegin,rend,clear,insert,size,swap

    l.pop_back(); // {8,6,11,22,33,2,5}
    l.pop_front(); // {6,11,22,33,2}

    for (auto i : l){
        cout<< i <<" ";
    }
    // we cannot access element as l[index] as it is doubly linked list
}
```

-> ==**They have Bi-directional Iterators**==
-> we need to use functions like  : 
 1) std:: advance (start_iterator , distance)  -> returns void (modifies og iterator)
 2) std:: prev (start_iterator , distance)  -> returns new iterator (does not modify og iterator)
 3) std:: next (start_iterator , distance) -> moves the given iterator ahead by given distance                                                                         (returns modified iterator)
-> An example of these Functions :
 ```cpp
#include<iostream>
#include<list>
using namespace std;
int main(){
	list<int> l = {11,21,31,14};
    l.push_back(5); // {11,21,31,14,5}
 
    l.insert(next(l.begin(),3),99); // {11,21,31,99,14,5}
    for (auto it : l) cout<< it <<" "; cout<<"\n";
    
    l.insert(next(l.end(),5),88); // {11,21,31,99,88,14,5} 
	// next() should be saying it to move 5 indices ahead but it should be out of       bound 
	// but happens is it wraps around  the list and start iterating from index '0'     WHY??????
    for (auto it : l) cout<< it <<" "; cout<<"\n"; 

    auto it = l.begin(); // it at index=0 
    advance(it,2);// it at index=2
    l.insert(it,56); // {11,21,56,31,99,88,14,5}
    for (auto it : l) cout<< it <<" "; cout<<"\n";

    l.insert(prev(l.end(),3),47); // {11,21,56,31,99,47,88,14,5}
    for (auto it : l) cout<< it <<" "; cout<<"\n";
}
```
###### **DEQUE :**
->==**They have Random Access Iterators**==
```cpp

```

| Function         | Vector | Deque | List |
| ---------------- | ------ | ----- | ---- |
| **push_back()**  | ✅      | ✅     | ✅    |
| **pop_back()**   | ✅      | ✅     | ✅    |
| **push_front()** | ❌      | ✅     | ✅    |
| **pop_front()**  | ❌      | ✅     | ✅    |
| **at()**         | ✅      | ✅     | ❌    |
| **front()**      | ✅      | ✅     | ✅    |
| **back()**       | ✅      | ✅     | ✅    |
| **insert()**     | ✅      | ✅     | ✅    |
| **erase()**      | ✅      | ✅     | ✅    |
| **splice()**     | ❌      | ❌     | ✅    |
| **sort()**       | ❌      | ❌     | ✅    |
| **reverse()**    | ✅      | ✅     | ✅    |


###### **STACK :**
-> LIFO : Last In First Out
-> ==**Cannot be iterated upon**==
```cpp
#include<bits/stdc++.h>
using namespace std;
int main(){
    stack<int> st;
    st.push(1); // {1}
    st.push(2); // {2,1}
    st.push(3); // {3,2,1}
    st.push(4); // {4,3,2,1}

    cout<< st.top(); // prints 4 but does not remove it 

    st.pop(); // removes the most recent element i.e. 4 but it does not returns 4
    
    cout<< st.size(); // 3
    cout<< st.empty(); // gives True if no elements and vice-versa

    stack<int> s1 ,s2;
    s1.swap(s2); // swaps the two stacks
}
```

###### **QUEUE :**
-> FIFO : First In First Out
-> ==**Cannot be iterated upon**==
```cpp
#include<bits/stdc++.h>
using namespace std;
int main(){
    queue<int> q;
    q.push(1); // {1}
    q.push(2); // {1,2}
    q.push(3); // {1,2,3}
    q.push(4); // {1,2,3,4}

    q.back() += 5; //.back() corresponds to most recent which is the last element 4
    cout<< q.front() <<" "<< q.back();
	// q.front() prints the first inserted element and q.back() prints the last        inserted element 

    q.pop(); // removes the first inserted element i.e. 1 but it does not returns 1
    
    cout<< q.size(); // 3
    cout<< q.empty(); // gives True if no elements and vice-versa

    queue<int> q1 ,q2;
    q1.swap(q2); // swaps the two queues
}
```


###### **PRIORITY_QUEUE :**
-> guarantees the largest element on top , also known as maximum heap
-> ==**Cannot be iterated upon**==
```cpp
#include<bits/stdc++.h>
using namespace std;
int main(){
    priority_queue<int> pq;
    pq.push(2); // {2}
    pq.push(1); // {2,1}
    pq.push(5); // {5,2,1}
    pq.push(10); // {10,5,2,1}

    cout<< pq.top(); // gives the topmost element
    pq.pop(); // removes the topmost element

    cout<< pq.size(); // 3
    cout<< pq.empty(); // gives True if no elements and vice-versa

    queue<int> q1 ,q2;
    q1.swap(q2); // swaps the two queues

    // minimum heap (guarentees smalllest element on top)  
    priority_queue<int,vector<int>,greater<int>> pq;
    pq.push(10); // {10}
    cout<< pq.top() <<"\n";
    pq.push(11); // {10,11}
    cout<< pq.top() <<"\n";
    pq.push(9); // {9,10,11}
    cout<< pq.top() <<"\n";
    pq.push(8); // {8,9,10,11}
    cout<< pq.top() <<"\n";
}
```


###### **SETS :**
-> stores in sorted array and stores unique only 
-> ==**They have Bi-directional Iterators
```cpp
#include<bits/stdc++.h>
using namespace std;
int main(){
    set<int> s;
    s.insert(1); // {1}
    s.emplace(2); // {1,2}
    s.insert(2); // {1,2}
    s.insert(4); // {1,2,4}
    s.insert(3); // {1,2,3,4}
    s.insert(5); // {1,2,3,4,5}
    for (auto i = s.begin() ; i != s.end() ; i++) cout<< *i <<" ";

    // begin() , end() , rbegin() , rend() , size()
    // empty and swap() are same as above

    //* ACCESSING ELEMENTS 
    auto i = s.find(3); // returns iterator to 3 in s 
    // if an element is not in the set it returns s.end()
    // {1,2,3,4,5}
    auto i = s.find(8); // returns iterator to memory location next to 5 

    //* ERASING ELEMENTS FROM A SET     
    s.erase(5); //removes 5 // takes logarithmic time 
    auto it = s.find(5);
    s.erase(it); // does the same as above erase() //this takes constant time
    // {1,2,3,4,5,6,7}
    auto it1 = s.find(2);
    auto it2 = s.find(5);
    s.erase(it1,it2); // s={1,5,6,7} does not removes the end limit
    // .erase(start , end)

    int count = s.count(1); // since set stores unique only so 1 if there o is not 
}
```


###### **MULTI-SET :**
-> stores in sorted order ,  can store multiple instances of single element 
-> ==**They have Bi-directional Iterators
```cpp
#include<bits/stdc++.h>
using namespace std;
int main(){
    multiset<int> m1;
    m1.insert(1); // {1}
    m1.insert(1); // {1,1}
    m1.insert(1); // {1,1,1}
    for (auto i = m1.begin() ; i != m1.end() ; i++) cout<< *i <<" ";
    cout<<"\n";

    int cnt = m1.count(1); // returns the total occurences of 1 

    m1.erase(1); // removes all occurences of 1
    m1.erase(m1.find(1)); // removes only a single 1

    multiset<int> m2={1,2,2,3};
    for (auto j = m2.begin() ; j != m2.end() ; j++) cout<< *j <<" ";
    
    m2.erase(m2.find(1) , m2.find(1)+2); // this doesn't work as set and multiset uses bidirectional iterators and hence + is not supported 
	// correct way to do it 
    auto it = m2.find(2); 
    advance(it,5);
    m2.erase(m2.find(2),it);

    // what if i want to remove all instances of a particular element 
    multiset<int> m3={1,1,2,2,2,3,4,5,5};
	pair<multiset<int>::iterator,multiset<int>::iterator> range =      m3.equal_range(2); // or maybe you can just use auto 
    // did this to show that equal_range() returns a pair of iterators 
    cout<< *(range.first) <<" "<< *(range.second);
    // range.first has first instance of 2 
    // range.second has first instance of the next number greater than 2  in this case 3

    // rest all functions are same as set
}
```

###### **UNORDERED_SETS:
```cpp
#include <unordered_set>
#include <iostream>
int main(){

    std::unordered_set<int> uset;  // Empty unordered set
    std::unordered_set<int> uset2 = {1, 2, 3, 4}; // Initialize with values

    // Insert elements
    uset.insert(10);
    uset.insert(20);
    uset.insert(30);
    uset.emplace(40);

    // Check if element exists
    if (uset.find(20) != uset.end()) {
        std::cout << *(uset.find(20)) <<"\n";
    }

    // Erase elements
    uset.erase(10);

    // Iterate through elements
    for (const auto& element : uset) {
        std::cout << element << " ";
    }
}
```
###### **MAPS :**
```cpp
#include<bits/stdc++.h>
using namespace std;
int main(){
    map<int,string> mpp;
    map<int,pair<int,int>> mpp1;

    mpp[1]="Obi-Wan Kenobi"; // 1 is the key and 2 is the value
    mpp.emplace(2,"Anakin"); // 2 is key and Anakin is value
    mpp.insert({3,"Leia"});
    mpp[4]="Padme";

    //* Iterating over a map
    for (auto i : mpp){
        cout<< i.first <<" "<< i.second<<"\n"; // i.first gives key and i.second gives value
    }

    cout<< mpp[1] <<"\n";
    cout<< mpp[3] <<"\n";

    auto it = mpp.find(2);
    cout<< it->first <<"\n";
    cout<< (*it).second <<"\n";

    auto it1 = mpp.lower_bound(2); // returns an iterator to the first pair whose key is >=2
    auto it2 = mpp.upper_bound(3); // returns an iterator to the first pair whose key is >3
    cout<< it1->first <<"\n"; 
    cout<< it2->first <<"\n";    
}
```

###### **MULTIMAP :
* stores multiple keys 
* cannot use mpp\[key]
* rest everything is same as maps 
```cpp
#include<iostream>
#include<map>
using namespace std;
int main(){
    multimap<int,string> mmap = {{2,"Luke"},{2,"Leia"}};
    mmap.emplace(1,"Yash");
    mmap.insert({1,"Ishaan"});

    // Find all values for a specific key
    auto range = mmap.equal_range(2);
    for (auto it = range.first; it != range.second; ++it) {
        std::cout << it->first << ": " << it->second << "\n";
    }

    cout<< mmap.find(1)->second; // returns a pointer to first inseretd instance with key given in argument
}
```

###### **UNORDERED_MAPS :
```cpp
#include <unordered_map>
#include <iostream>
int main(){
    std::unordered_map<std::string, int> umap;

    // Insert key-value pairs
    umap["apple"] = 5;
    umap["banana"] = 3;
    umap.insert({"orange", 8});

    // Access elements
    std::cout << "Apples: " << umap["apple"] << "\n";

    // Check if key exists
    if (umap.find("banana") != umap.end()) {
        std::cout << "Banana found with value: " << umap["banana"] << "\n";
    }

    // Safer access using at() (throws exception if key doesn't exist)
    try {
        std::cout << umap.at("grape") << "\n";
    } catch (const std::out_of_range& e) {
        std::cout << "Key 'grape' not found\n";
    } 
    // more about this in KUCH KAAM KI BAATEIN

    // Iterate through elements
    for (const auto& pair : umap) {
        std::cout << pair.first << ": " << pair.second << "\n";
    }

    // Erase elements
    umap.erase("apple");
}
```
Learn more about Exception handling : #Some_Concept_Of_Error_Handling 

### **2) ALGORITHMS :
