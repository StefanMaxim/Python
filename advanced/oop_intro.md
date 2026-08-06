# Intro to OOP through Python

## Pythonic Objects

To understand Python, first understand its layers of abstraction:

Your Python program
        ↓
Python's object model
        ↓
CPython's C implementation
        ↓
Machine memory and CPU instructions

**Python's Object Model**:
This is functionally the language semantics (The abstract idea behind how the language ought to function):
- Objects have identities and types
- Attributes can be accessed
- Classes create instances
- Methods bind to objects
etc(will be explained later).

**CPython**:
CPython is the actual, standard implementation of those rules, largely written in C.
Other implementations, like Pypy exist, but this is the most common

### Memory as bytes:
Every running process has a virtual memory space (read up on processes to get the gist). Conceptually, it resembles a large array of bytes:

Address        Contents
0x1000         01101010
0x1001         00000001
0x1002         11100010
...

Of course, it is more complicated than that, but the CPU in reality mostly just reads bytes from this array,
loads them into registers (small, fast units of memory closer to the cpu), operates on them (and stores the result in some other register), and then writes it back to memory

The CPU does NOT know what these bytes represent, be them:
an integer,
a string,
a Person,
a Python class,
a function,
or a list.

**KEY** Those meanings come from conventions made by the programming language, the compiler, or the runtime(the piece of software responsible for running the code, handling the memory, and other runtime tasks)

#### C Pipeline Brief:
>EXE: 
In C, suppose you write:

```c
int main() {
    int x = 42;
    return 0;
}

```
1. At first, this command is just characters on disk:
i n t  x  =  4 2 ;

2. Compiler processes it, and understands:
- create a variable named x
- its type is int
- initialize it with value 42

3. Compiler generates the assembly code(opcode) representing that line
on 64 bit x86, might look something like:

```assembly
mov DWORD PTR [rbp-4], 42
```
Breakdown:
    mov (overloaded command, used to move things from place to another, be it from memory to register, register to register,
    or literal to register)

    - DWORD is the size/amount of bytes to move (BYTE = 1 byte, WORD = 2 bytes, DWORD = 4 bytes, QWORD = 8 bytes)

    - PTR is pointer, it tells the assembler that the thing inside the [] is a memory address

    - [rbp-4] = address of the Register Base Pointer minus 4 (look at stack notes to understand why) (loosely, stack expands into
    - low memory, and -4 bc need 4 bytes of space in the current stack frame to write) (also, [] means access the memory at that point, dont just use the address, but actualy dereference it and use what remains)

    - 42 the immediate (constant) to write 

**NOTICE** there is no "x" in this command! X only exists for debugging purposes. Its now all just memory and addresses!

4. Assembler converts the assembly code into bytes (machine code)

exe: C7 45 FC 2A 00 00 00 (last 4 bytes are the number in binary, little endian)

And the resulting bytes are stored in some executable file (like the linux ELF, read about that). which also contains:
- machine code
- constants
- symbols
- debug info

5. You run the program:

./myprogram

OS creates a new process + virtual memory space according to the loader and the executable:
+--------------------+ 0x00000
| Code (.text)       |
+--------------------+
| Globals (.data)    |
+--------------------+
| Heap               |
|                    |
|                    |
+--------------------+
|                    |
| Stack              |
| grows downward     |
+--------------------+ 0xFFFFF

6. CPU begins execution of the instructions
Its instructions are found in the Code (.text) section, and goes one by one, untill it reaches:
mov DWORD PTR [rbp-4], 42

Suppose RBP = 0x7fffffffe000
RBP-4 => 0x7fffffffdffc

Thus, the instruction means "memory at 0x7fffffffdffc = 42"

7. CPU executes instruction:

> Fetch:

Instruction fetched into instruction cache from memory

C7 45 FC 2A 00 00 00
        ↓
CPU

> Decode:
CPU realizes it must

Operation:
Store 32-bit immediate

Destination:
RBP - 4

Value:
42

> Execute
CPU computes: address = RBP - 4
0x7fffffffe000
-          0x4
----------------
0x7fffffffdffc

> Write
CPU sends to memory bus:

Address = 0x7fffffffdffc

Data = 42

Cache recieves the write, propagates to memory if necessary

8. What was stored:

42 as hex is: 0x2A
and in binary is: 00101010

as a 32 bit integer:
00000000
00000000
00000000
00101010 (using normal notation)

However, on a CPU that uses little endian (least significant bit in low addresses):

Address          Value

0x...ffc         2A (low)
0x...ffd         00
0x...ffe         00
0x...fff         00 (high)

9. Later, when accessing x, exe:
printf("%d\n", x);

compiler generates the assembly:
mov eax, DWORD PTR [rbp-4] **NOTICE: ONLY THE COMPILER KNOWS WHAT "X" MEANS, OTHERWISE IT DOESNT EXIST**
and the stuff is repeated







The compiler knows that that specific memory address / CPU register can be interpreted as an int (by reading it, and the)
and then generates instructions that treat those bits as an integer.




