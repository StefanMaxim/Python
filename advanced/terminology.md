# OOP Terminology:

Class = blueprint for making objects
Object = an instance of a class

Member = adhoc word describing something that belongs to class or interface( fields, constructors,methods,nested classes,etc)

Field= variable declared in a class. Instamce field each instance has own version vs static field means shared by the class final just means cannot be reassigned. Variable is closer to the c definition of object: a region in memory that represents a value.

Note: python calls then attributes not fields.also user members.

Differs from C difinition of Object:
when you type
```c
int x = 42;
```
4 ideas at play:
This defines, declares, and initializes an object on the stack, which in C means a region of memory whose contents represents a value (in this case, 42):
0x1003  00
0x1002  00
0x1001  00
0x1000  2A (42 in hex)

0x0000002A is the hex representation of 42, 

X is the identifier, a string used to refer to the underlying object that it points to. 

int is the type, which is a way of specifying the set of possible values the object can respresent alongside other metadata
like the objects size in memory, and offsets and such

42 is the value, an abstract concept representing the idea of 42 (note: "42" is just arabic numeral used to represent the
idea of 42)

Lastly, A variable is just a named object whose contents can be read during runtime.
this makes a constant int a variable, wheras a string literal is not.


