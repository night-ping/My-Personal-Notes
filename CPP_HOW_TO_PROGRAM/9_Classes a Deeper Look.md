# 9_Classes a Deeper Look

> book : C++ How To Program 10e.

### 9.2

Note 1:
placing a complete class definition in a header reveals the entire implementation of the class to the class's clients.
and the convential at software engineering is that to use the object of the class, the client code needs to know **only:**

- what member function to call.
- what arguments to provide to each member function.
- what return type to expect from each member function.

**The client code doesn't need to know how those functions are implemented**

Note 2: Two important C++ SWE concepts

- Separating interface from implementation.
  - class interface is to show what you can do with this class without tell how the internal implementaion done.
  - separating class into two files 1. header have class definition 2. cpp file have memeber function definition.
- using and guard in a header to prevent the header code from being included (defined) into the same source code file more than once.

#### 9.2.5 Scope resolution operator ::

this operator ties each member function to its class definiton e.g. `Time::setTime()` without this operator the compiler can't know that this function a member function of this class, instead think that it a global function like main().

#### 9.2.6 include class header in the source code file.

Note 3: why must include header in source code file?

- to indicate that the member function in the source are part of that class
- compiler uses .h files to ensure :
  - the first line of each member function matches its prototype in the .h file
  - that each member function knows and can access the class's data members and other member functions

#### 9.2.7 Throwing exceptions

- `throw` used to throw an exception , that throw later want to be catched by `try .. catch`
- `throw` statement creates a new object (temporary object e) of type `invalid_argument` using the constructor and initialized it with string value as an argument.
- after that the object e can be printed using `e.what()`

#### 9.2.8 string stream processing

- objects from `ostringstream` works the same like cout, but they write their output in memory (buffer) and then use str member function to get the formatted string.

#### 9.2.12 using class Time

- separating Time's interface from the implementation of its member function does not affect the way that the client code uses the class . it affect only how the program is compiled and linked .

### 9.3 linking process

to create executable time application, the link process like this:

- the object code for main function
- the object code for class time member funtion implementations
- the C++ std library object code for C++ classes string used by both the class-implementation and client-code programmers.

--> the linker output is exe version of time application that user can execute ..

### 9.4 Class scope and accessing class members

- within class scope all member are accessible by all of that member's functions and can be referenced by name
- outside class's scope only `public` class members are referenced through:
  - object name -- using (`.`)
  - reference to an object name -- using (`.`)
  - pointer to an object -- using (`->`)

> we refer to these as **handlers**

### 9.5 Function types (Access and utility)

- access funcitons -- can read or display data not modify e.g. getters

  - another version of it called predicate function
    use to test the truth or falsity of conditions.

- utility functions (helper functions) -- is a private member function that supports operations of a class's other member funcitons . utility stay private because they're not intended for use by the class's clients .

### 9.6 constructors with default arguments

Note 4 : Set and Get access private data

in our example we make member functions call getters and setters many times, and these set and get those who access to private data , consider making a modify of private data representation the only will need modify are set and get not other member functions, the lession learned is using set and get like that make code more maintainable .

#### 9.6.2 overloaded constructors and delegating constructors.

overloaded function known from function signature :

- function name.
- no. args
- arg types
- arrange of args

overloading happen when 2 function have identical name in same scope with different in parameters

> constructor like functions (actually constructor is a function) can also be overloaded.

- overloaded constructor allow objects to be initialized with different types and/or number of arguments
- to averload a constructor, provide in the class definition a prototype for each version of the constructor with separated constructor definition for each overloaded version.

```c++
time();
explicit time(int);
time(int, int);
time(int, int, int);
```

- these constructors can have common code so c++ provide a way the constructor can delegates its work to another one

```c++
Time::Time() : Time{0, 0, 0} {} // delegate to Time{int, int, int}
Time::Time(int hour) : Time{hour, 0, 0} {}
Time::Time(int hour, int minute) : Time{hour, minute, 0} {}
```

### 9.7 Destructors

a special member function `~Time()` it's the complement of the constructor. it may not specify paramters or return type

- it called implicitly when the object is destroyed . e.g. when the program execution leaves the scope in which that object was instantiated.

- destructor itself doesn't actually releases the object's memory- it performs termination housekeeping before the object memory reclaimed. so the memory may be reused to hold new objects.

- every class have exactly one destructor , if you don't explicitly define one , the compiler defines an empty destructor

### 9.8 When constructors and destructors are called ??

- constructors and destructors implicitly when object are created and when they're about to removed from memory

#### 9.8.1 constructors and destructors for object in Global Scope

- constructor for global objects called before anyother function e.g. before main
- the corresponding destructor are called when main terminates

- function `exit()` terminate without execute the destructors of local objects
- function `abort()` terminate without execute any of them

#### 9.8.2 C and D for non static local objects

- c : when execution reaches the point where the object is defined. (every time)
- d : when the execution leaves the object scope

#### 9.8.3 C and D for static local objects

- c : called once when reached the point the object define at .
- d : when main terminate or `exit()` function called

### 9.9 Returning a rference or a pointer to a `private` data member is dangerous

simply it break the encapsulation concept

- return a reference to a private data member then assign it to reference make it like a backdoor using this reference to modify the vlaue of private data member
- another way to break it is to use the returned reference directly as a lvalue and assign it an invalid value it will accept and modify the original !!!!

### 9.10 Default Memberwise Assignment

- using assign operator `=`
- each data member at right object copied into the same data member of left object
- this can done too using copy constructor
  > memberwise assignment can cause a serious problems when used with a class whose data members contain pointers to dynamically allocated memory; this will discussed in ch 10.

### 9.11 const object and const member functions

- non-const function + non-const object = TRUE
- const function + non-const object = TRUE
- const function + const object = TRUE
- non-const function + const object = FALSE !!

adding `const` to function promise compiler of not modify data object

> usually constructor non-const use to instantiation a const object data member

### 9.12 Composition: objects as a members of other classes

rather rewrite a code and logic again , create an object of some class and treat it as a data member of another class (software reuse)

```c++
#include <iostream>
#include <string>
using namespace std;

// Class Time
class Time {
private:
    int hour, minute;
public:
    Time(int h = 0, int m = 0) : hour(h), minute(m) {}
    void print() const {
        cout << hour << ":" << (minute < 10 ? "0" : "") << minute << endl;
    }
};

// Class AlarmClock "has a" Time
class AlarmClock {
private:
    Time alarmTime;  // Composition: AlarmClock HAS a Time
public:
    AlarmClock(int h, int m) : alarmTime(h, m) {}
    void showAlarm() const {
        cout << "Alarm set for: ";
        alarmTime.print();
    }
};

int main() {
    AlarmClock myAlarm(7, 30);  // 7:30
    myAlarm.showAlarm();         // Output: Alarm set for: 7:30
}
```

```c++

#include <iostream>
#include <string>
using namespace std;

class Date {
private:
    int day, month, year;
public:
    Date(int d = 1, int m = 1, int y = 2000)
        : day(d), month(m), year(y) {}
    void print() const {
        cout << day << "/" << month << "/" << year << endl;
    }
};

class Employee {
private:
    string name;
    Date birthDate;
public:

    Employee(const string &n, const Date &b)
        : name(n), birthDate(b) {} // copy constructor

    void show() const {
        cout << "Name: " << name << ", Birth: ";
        birthDate.print();
    }
};

int main() {
    Date myBirthday(15, 8, 1990);
    Employee emp("Ali", myBirthday);

    emp.show();
}
```

### 9.13 friend functions and friend classes

- what is friend function?
  a function that not a member function to class but is can has the right to access the public, private, protected class members

  - who can be a friend?
    - standalone function
    - entire class
    - member function of other class

```c++
class MyClass {
    friend void myFriendFunction(MyClass &obj); // friend function can access all data of MyClass even private
};
```

```c++
class ClassTwo;

class ClassOne {
    friend class ClassTwo; // class two friend to all functions of class one
};
```

- friendship rules

1.  friendship granted, not taken -> if B want to be friend to A, A must who declare this friendship
2.  friendship not must be symmetric
3.  friendship not must be transitive

- what it's purpose??
  used when member function not enough to do a thing

### 9.14 Using This pointer

each clas has only one copy of its functionality, but there can be many objects of a class , so how do member function know which object's data members to manipulate???

the ANSWER is, every object has access to is own address through a pointer called `this` , it's not a part of the object itself, no it's pass by compiler as an implicit argument to each object's non-static member functions

Note : using this pointer to avoid naming collision (when both data member and parameter have same name)

```c++
// set hour value
void Time::setHour(int hour) {
    if (hour >= 0 && hour < 24) {
    this->hour = hour; // use this-> to access data member
}
else {
    throw invalid_argument("hour must be 0-23");
}
}
```

type of this pointer (depend on member function constant or not and object type e.g. Employee):

1.  non-const function -- `Employee* const`
2.  const function -- `const Employee* const`

this use implicitly but you can use it explicitly using `this->x` oprerator or doing a dereference `(*this.x)`

*this as a return value to member function return a reference to an object `& *this` this allow cascading calls

```c++
t.setHour(18).setMinute(30).setSecond(22)
```

### 9.15 static class members

only one copy shared across all objects from that class used to represent classwide information

- it initialize just once
- fundamental-type static data member initalize by default to 0
- it exist even no object created yet

how to access them?

- in case its private or protected -- it need a public member function or friend function to access or a static member function in case there's no object yet of the class.
- in case it public it can be accessed through `classname::`

benefits:

- use static for classwide information make use don't need to track each object or update multiple copoies for all objects that save memory and execution time

> static members shared between all objects and it belongs to class itself not a specific object
> static function use to access that static member without need for a pre-defined object.
