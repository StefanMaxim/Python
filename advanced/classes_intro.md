# Callable Function + Classes in Python

# Ints / Floats
In C, ints and floats are called primitive types
They are exclusively the 4bytes that they occupy, nothing more nothing less.
They are referred to by some pointer to the starting address, and the compiler keeps track of its size, so it knows
how much to read and from where. 

The same is true for Java, only it uses references rather than pointers for those objects, and pass by value for the rest. It also implements OOP aspects of objects, used for the Object Class of the primitive wrapper classes and general objects

In Python, EVERYTHING IS A CLASS/OBJECT (read definitions for these basic understandings)
Even things that would be primitives in other languages are objects here

int and double are classes, or more precisely **built-in type objects**
KEY: they are not functions, but classes are callable, so they use function syntax

exe:
int("3.14")
float(12)

Unlike in C, where only functions are callable, in Python all Functions, Classes, and Objects that implement **__call__**
can be called. Thus, int and float are callable type classes that return numeric objects

## Classes as Objects

```python
x = 5
```

Here:
- x is a reference that refers to the object representing the integer 5
- the object is an instance of the class <int>
- "int" itself (meaning the built-in type object) is also an object
- the class of "int" is type

Conceptually:
x(name) ────────────────► integer object 5
                         │
                         │ type
                         ▼
                    class int
                         │
                         │ type
                         ▼
                    class type

```python
type(x) #returns int
type(int) #returns type
type(type) #returns type
```

**NOTE:**
At the CPython level, the object exposed as int is really the global type object PyLong_Type

## HOW can classes be callable?

Given some class:

```python
class Person:
    def __new__(cls, name):
        print("Creating memory/object")
        return super().__new__(cls) #super() returns the super of that object, in this case type, since thats person's
        #metaclass

    def __init__(self, name):
        print("Initializing object")
        self.name = name
```
Calling it:

Sally = Person("Sally")


Roughly does this pseudocode process:

1. 
obj = Person.__new__(Person,"Sally")

which in turn invokes:
super().__new__(cls=Person) to actually make the obj

2. 
if isinstance(obj,Person):
    Person.__init__(obj,"Sally")

3. 
Sally = obj

**KEY** Since Person is an instance of type, calling Person invokes the call machinery of its metaclass, normally type.

### Aside on Metaclasses
AGAIN: EVERYTHING IN PYTHON IS A OBJECT!

And just like how objects are created from classes, classes are created from metaclasses:

Metaclass
    │
    ▼
Class
    │
    ▼
Object (instance)

In our example with 

Sally = Person("Sally")

type  ───────► Person ───────► p
(metaclass)      (class)      (instance)

**KEY NOTICE:**
>>> type(Sally)
<class '__main__.Person'>

>>> type(Person)
<class 'type'>

>>> type(type)
<class 'type'>

Here:
Sally is an instance of Person
Person is an instance of type
type is an instance of type (a special bootstrap case in Python)

#### Aside on "__main__.Person"
for Sally, __main__.Person is the fully qualified name of the class.

__main__ = The module where the class is defined
.Person = The class name

**KEY**
What is __main__?
EVERY PYTHON FILE IS A MODULE

exe:
```python
# people.py

class Person:
    pass
```

Then:
```python
>>> from people import Person
>>> Person
<class 'people.Person'>
```
NOTICE: class is identified via module name and then class name (this is for namespace reasons, since it was defined
in the people module)

NOW, SUPPOSE YOU DO:

```python
# app.py

class Person:
    pass
print(Person)
```

RUNNING:
```bash
python app.py
```
Prints:
<class '__main__.Person'>

**KEY**
Notice it doesnt say app.Person!
This is because you are running this module directly.
THE MODULE YOU ARE DIRECTLY EXECUTING IS RENAMED TO __main__ WHILE IT IS RUNNING
CAN SEE THIS YOURSELF VIA:

```python
print(__name__) #which will show __main__ in the directly executing program, and app if another file imports it
```

### Back to Metaclasses:
For:

class Person:
    pass

p = Person()
type(p)
outputting: <class '__main__.Person'>
means p is an instance of the class Person, which is defined in the module __main__ (the currently running script)


**KEY DISTINCTION**
CLASS VS CLASS OBJECT
> CLASS is the abstract idea / concept that classes represent, namely a blueprint used to create objects.

> CLASS OBJECT is the actual object in memory that represents that class

> Every time you define a class in a running script, you create a class object

exe:
class Person:
    pass

After Python executes that statement, it creates a class object named Person.

```python
>>> Person
<class '__main__.Person'>

>>> type(Person)
<class 'type'> #notice Person is an object because it has a type (namely "type" in this case)
```

> INSTANCE OF A CLASS VS CLASS OBJECT OF A CLASS
AGAIN, an instance of a class (like Person) is of type Person
WHERAS THE OBJECT CLASS "Person" is of type, type

The class object has its own methods, like __new__, __init__ etc, which can be called, and are implemented as a python
built-in

## Back to Classes and how they are callable

Again, suppose you have some class:

```python
class Person:
    def __new__(cls,name)
    print("Creates the memory space for the object")
    return super().__new__(cls) #returns an object instance of that class
    def __init__(self,name)
    print("Initializing Instance")
    self.name = name

Sally = Person("Sally")

```

Again, in pseudocode, this effectively does:

obj = Person.__new__(Person,name) #returns a reference to a new object on the heap created using the __new__ of Person type object

if instanceof(obj,Person):
    Person.__init__(obj,name) #init is the "constructor" part, which just initializes

p = obj

### call explanation:

NOTICE:
since Person is of type "type", Person.__new__(cls,name) is really invoking the call machinery of its metaclass
type's __new__ function, and just passing the Person type object and name to it

thus:
Sally = Person("Sally")
IS REALLY
Sally = type.__call__(Person,"Sally") (Where type is of type type, bc of bootstrapping)

AND THE MACHINERY COORDINATES:

1. type.__new__ for creating and returning an object of a given type
2. type.__init__ for initializing the object returned
3. Returns object to caller
(IF __new__ returns some object that is not an instanceof the requested class, does not invoke __init__)


## Constructors:
REMEMBER: __init__ alone is not the full constructor:

Class call
   │
   ▼
metaclass __call__
   │
   ├──► __new__: create/obtain the object
   │
   └──► __init__: configure the created object
   │
   ▼
return object

AT THE CPYTHON LEVEL, CORRESPONDS ROUGHLY TO SLOTS IN THE CLASSES PyTypeObject:
tp_alloc    reserve object memory
tp_new      create the object
tp_init     initialize the object
tp_free     release object memory

**NOTE**
for ordinary user-defined classes, tp_new uses the class's allocator and then tp_init invokes __init__
For immutables however, it is reccomended that they preform their important initialization in tp_new, while mutable
types can perform most initialization in tp_init

This is important for int and float

**NOTE 2**
HOW DOES IT KNOW HOW MUCH TO CREATE FOR THE OBJECT? IE IF __new__ is before the __init__, 
how does it know how much space to allocate if it doesnt know all of the instance variables?
Answer: RECALL, YOU PASS THE TYPE OBJECT WHEN CREATING ITS INSTANCE, THIS WAY, IT KNOWS WHAT TO CREATE:
obj = Person.__new__(Person,name)
Person here is a class object, representing the Person class, but is really of type "type"
thus, Person.__new__() is really the __new__ method of its metaclass, type (a python builtin)

## More on object creation:



## Why int and float use __new__


