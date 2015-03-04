The implementation details for constructing _Three Address Code_ from _Abstract Syntax Tree_.

## Algorithm for reusing temp varibables

1. Keep a global counter ```tmp_counter```, initialized to 0.
2. In the ```newtmp()``` function, first look up the local symbol table to see if tmp variable ```$(tmp_counter)``` already exists, if so, return ```$(tmp_counter)```, otherwise, create a tmp variable ```$(tmp_counter)```, then increment ```tmp_counter``` by one. 
3. Whenever a tmp variable is used as an operand (appeared on the LHS), increment ```tmp_counter``` by one, because each temporary name will be assigned and used exactly once, which is true in the majority of cases.

So the value of ```tmp_counter``` always indicates the next available tmp variable to use. Either it has been created or not.

_Question_: at the end of generating TAC for each function, would ```tmp_counter``` be 0? I think so, since tmp variables are going to assigned to some destination eventually. But we need to test to see if this is true.

## How to assign stack space for each local and tmp variable?
At the end of generating TAC for each function, simply scan the local symbol table, since local symbol table is maintained only for the current function that is under processing, after that, it will be cleaned up and for the use of the next function. When scanning the local symbol table, do ignore the formals(parameters passed to the function) since they will be placed above the stack frame pointer ($fp).

Since all locals and tmp variables will be place under $fp, so we just need to assign an offset to $fp for each of them. Note this offset should be negative since they are in lower address than $fp.

_Question_: do we need to align the space allocated for char or char array to 4-byte? I think the answer is no since MIPS can load or store one byte using ```lb``` or ```sb```.

## How to assign space for each formal parameter passed to a function?
Information about formal parameters is also in local symbol table, but since it is a hash table, we don't know which one comes first, which one goes to the end. Fortunately, the global symbol table entry for the function has a linked list ```formals```. So we can use these two pieces to assign space for formals, which is also an offset to $fp, just this offset is positive since they will place in the higher address than $fp.

## Memory for global variables
No need to assign space for global variables during TAC generation since they can be accessed directly via variable names.