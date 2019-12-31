# Arguments:
There are three types of arguments: Literals, Memory, and  Registers.

Each of these has a prefix to let the parser know which type of argument it is.

## Literals
Literals are the simplest argument type. They are constants that never change. Their prefix symbol is '#'
## Memory
Memory type arguments are the most versatile type. You can store values and retrieve values from any location in the 32 byte memory. The prefix for a memory type argument is '$'
## Registers
The registers are the most useful type of arguments. They give you information about the environment of the rocket, and can inform you of the state of the rocket. The prefix for an register type argument is '!'