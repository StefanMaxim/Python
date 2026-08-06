x=5
#print(type(x))
#print(type(int))


class Person2:
    def __init__(self, name):
        self.name = name

pers = Person2("Bob")

print(type(Person2))

print(id(pers)) #this returns 4397966800, which in CPython (the standard python implememntation) returns the decimal version of the
#objects virtual memory address

print(hex(id(pers)))
# 0x106234a90 this is the actual hex address. Python guarentees that the id is the same for the lifetime of the object
# it just so happens that in CPython, it is the address of that object

''' 
Rough implementation

static PyObject *
builtin_id_impl(PyModuleDef *self, PyObject *v)
{
    PyObject *id = PyLong_FromVoidPtr(v);
    return id;
}


Rough Idea: Just guarentees at the Python Language level that it is 
1. Unique, and
2. The same for the entire lifetime of that object

Here, v is a C pointer to the python object, converted into a python integer:
PersonObject *pointer = ...;
unsigned long address = (unsigned long) pointer;

'''

# At that point in memory, conceptually there is a C struct that represents the object:
'''
typedef struct {
    PyObject_HEAD
    PyObject *dict;
} Person2Object;

with the object being:
typedef struct {
    Py_ssize_t ob_refcnt; #the object's reference count (number of references pointing to it)
    PyTypeObject *ob_type; #pointer to its type, Person2
} PyObject;



Thus, near the address: 0x10623a5d0

it stores information like:
- the object's reference count
- a pointer to its type, Person2
- information used to find its attributes
- indirectly, the value of pers.name

Likely, it doesnt even have its attributes in its own datablock, instead, it has an attribute dict:

pers.__dict__
# {'name': 'Bob'}

with the dictionary containing a reference to the name object, a separate python string object


NOTE: pers IS NOT  the object!
its just a name stored in the current namespace that refers to an object
thus, id(pers) returns the id of the object it is currently pointing to, not the address of a special variable container "pers"

can assign other = pers, and then

pers  ----\
           --> same Person2 object
other ----/



NOTE: CRUTIAL!!! that object is NOT the one that is created for every instance, that is just the type object that describes how
instances of Person2 should be allocated and interpreted

typedef struct {
    PyObject_HEAD //this is CPython macro which expands to PyObject ob_base;
    PyObject *dict;
} Person2Object;

Thus, struct becomes:

typedef struct {
    PyObject ob_base;
    PyObject *dict;
} Person2Object;

This is by design: this way, all python objects have the same header. By beginning with the same PyObject prefix, every longer structure
can be treated as a PyObject* (meaning you can interpret the address as referring to an object!)



## Example Python Object:




