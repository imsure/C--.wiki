The implementation details for constructing _Three Address Code_ from _Abstract Syntax Tree_.

## Algorithm for reusing temp variables

1. Keep a global counter ```tmp_counter```, initialized to 0.
2. In the ```newtmp()``` function, first look up the local symbol table to see if tmp variable ```$(tmp_counter)``` already exists, if so, return ```$(tmp_counter)```, otherwise, create a tmp variable ```$(tmp_counter)```. No matter how, we need to increment ```tmp_counter``` by one.
3. Whenever a tmp variable is used as an operand (appeared on the RHS), decrement ```tmp_counter``` by one, because each temporary name will be assigned and used exactly once, which is true in the majority of cases.

So the value of ```tmp_counter``` always indicates the next available tmp variable to use. Either it has been created or not.

_Question_: at the end of generating TAC for each function, would ```tmp_counter``` be 0? I think so, since tmp variables are going to assigned to some destination eventually. But we need to test to see if this is true.

_Question_: what if a tmp variable is used to hold an array address? Can we reuse this variable? I think the answer is NO because during the MPIS assembly code generation, we need to distinguish from the tmp variables that hold an array address from those that hold intermediate values.

## How to assign stack space for each local and tmp variable?
At the end of generating TAC for each function, simply scan the local symbol table, since local symbol table is maintained only for the current function that is under processing, after that, it will be cleaned up and for the use of the next function. When scanning the local symbol table, do ignore the formals(parameters passed to the function) since they will be placed above the stack frame pointer ($fp).

Since all locals and tmp variables will be place under $fp, so we just need to assign an offset to $fp for each of them. Note this offset should be negative since they are in lower address than $fp.

_Question_: do we need to align the space allocated for char or char array to 4-byte? I think the answer is no since MIPS can load or store one byte using ```lb``` or ```sb```.

## How to assign space for each formal parameter passed to a function?
Information about formal parameters is also in local symbol table, but since it is a hash table, we don't know which one comes first, which one goes to the end. Fortunately, the global symbol table entry for the function has a linked list ```formals```. So we can use these two pieces to assign space for formals, which is also an offset to $fp, just this offset is positive since they will place in the higher address than $fp.

## Memory for global variables
No need to assign space for global variables during TAC generation since they can be accessed directly via variable names.

## How to handle string constant?
Create tmp variable in the global symbol table for string constant. Since string constant will eventually be in the .data section in the MPIS assembly, thus the name of tmp variable will be the label for the string, and the string itself will also be stored in the symbol table.

## Types of tmp variables
- ```t_Tmp_Var```: regular tmp variables holding intermediate values. stored in local symbol table;
- ```t_Tmp_Addr```: tmp variables holding an array address. stored in local symbol table;
- ```t_Tmp_Strcon```: tmp variables holding the address to a string constant. stored in global symbol table. string constant will appear in the data section in the MPIS assembly.

Note that tmp reuse only applies to ```t_Tmp_Var```.