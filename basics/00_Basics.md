# Python Fundamentals
Notice the key differences between this and other coding languages:

**Key Part: CPython**

It FEELS like magic because you arent writing the real OS-level entry point.
When you run "python hello.py"

The CPython interpreter interprets the file, compiles it into an executable, and then executes the file.
The hello.py file is treated as a top-level module, not as a class or function that must contain main

hello.py text
- CPython process starts
- file is decoded and tokenized
- tokens are parsed into an AST (read notes on ASTs and parsing)
- AST is compiled into a code object containing bytecode
- CPython creates a __main__ module namespace
- CPython executes the bytecode instruction by instruction
- print is found in builtins
- print writes "Hello World\n" to sys.stdout

## Python "main module"
in c, you write

int main() {
    printf("Hello World");
}
BC C compiler must know where function execution begins.
In python, that entry point is inside the interpreter executable! (under the hood, its all c!)

In CPython source, file 
> Programs/python.c 
file contains a C main function, which in turn calls Py_BytesMain(argc, argc)

Thus, when you write:
"print("Hello World")", you are not defining an entry pt, but rather giving source code
to an already running interpreter

CPython's startup code initializes the runtime, reads command-line configs, and
runs requested script, command, module or Repl

True structure is closer to:

int main(int argc, char **argv) {
    initialize_python_runtime();
    read_user_file("hello.py");
    compile_it();
    execute_it_as___main__();
    finalize_python_runtime();
}


## What about the .py file

Python concept: **code block**

In C, program build around compiled functions. OS starts compiled program, and C runtime
calls main() function


# OOP Fundamentals:

In Python, unlike other langauges like C where everything is just bytes, or Java, with some primitives 
(variables stored on the stack, assuming not dynamically allocated) EVERYTHING IS AN OBJECT, AND EVERYTHING IS STORED
ON THE HEAP.


Objects on Heap:

Stack and Heap Python:

In python everything is an object (every value, int, lists, functions…) are allocated on the heap
Heap is region of memory allocated by python runtime.
So when you write x = [1,2,3]

1: the class object list is on the heap (the blueprint for making list objects)
2: the instance of the class list(), the list [1,2,3] also lives on the head (the actual instance)
3: the pointer (reference) to the list, x, lives on the stack frame as metadata inside the current functions namespace

When you pass x to another function, you are passing the reference, not the object itself. Thus, passing the list (x) to another function can modify the original one
Since both names point to the same object on the heap

When there are no more references to an object, python garbage collector automatically cleans it up.

DIFFEREENCE BETWEEN OBJECT AND NOT OBJECT:
In python, when you write x = 2
It creates the object int 2 on the heap and the reference to it x. 
But this isn’t just a collection of bytes, it’s a piece of data + metadata!
