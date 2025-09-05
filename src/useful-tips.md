
```cpp
std:: vector<int> :: iterator i = v1.begin();
// above line illustrates a iterator concept they work and feel like pointers
```

```cpp
int x=5;
auto& y = x;
// y is a reference to x i.e. it works like an alias to x 
// in short x and y are two names for the same memory address 

auto keyword helps to automatically assign datatype 
```

```cpp
// equal_range()
multiset<int> m3={1,1,2,2,2,3,4,5,5};	pair<multiset<int>::iterator,multiset<int>::iterator> range = m3.equal_range(2); // or maybe you can just use auto 
// did this to show that equal_range() returns a pair of iterators 
cout<< *(range.first) <<" "<< *(range.second);
// range.first has first instance of 2 
// range.second has first instance of the next number greater than 2  in this case 3
```

```cpp
std:: vector<int> :: iterator i = v1.begin();
// above line illustrates a iterator concept they work and feel like pointers
```

```cpp
int x=5;
auto& y = x;
// y is a reference to x i.e. it works like an alias to x 
// in short x and y are two names for the same memory address 

auto keyword helps to automatically assign datatype 
```

```cpp
vector<int> v={11,22,33}
cout<< v1[3]; // as index 3 does not exist in the vector it creates it and initializes with 0

// safer alternative 
cout<< v1.at(3); // throws error as index 3 does not exist 
```



#Some_Concept_Of_Error_Handling
```cpp
const std::out_of_range& e
│    │                 │ │
│    │                 │ └─ Variable name
│    │                 └─ Reference (&)
│    └─ Exception type
└─ const qualifier
```
#### Each Component

(1) std::out_of_range
• This is an exception class defined in
• It's thrown when trying to access elements outside valid range
• Inherits from std::logic_error

(2) & (Reference)
• Catches the exception by reference instead of by value
• More efficient - no copying of the exception object
• Preserves polymorphism - if there are derived exception types

(3) const
• The exception object is read-only
• You can't modify the exception inside the catch block
• Good practice - you typically only read exception info, not modify it

(4) e
• Just the variable name for the caught exception
• You can name it anything: e, ex, exception, error, etc.

#### What Else Can we do with it : 
```cpp
try {
    map.at("nonexistent");
} catch (const std::out_of_range& e) {
    std::cout << "Error: " << e.what() << std::endl;  // Get error message

	// Get exception type name
    std::cout << "Exception type: " << typeid(e).name() << std::endl;
    
    // You CANNOT do this (because of const):
    // e.some_modifier_function();  // Compilation error
}
```
