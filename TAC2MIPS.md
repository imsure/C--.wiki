## MIPS architecture

* Stack grows from high addresses towards low addresses. $sp points to the top of stack, with the next available work at 4($sp)
* Load/Store architecture. Arithmetic instructions typically operate only on registers.
* Memory is byte addressable, with 32-bit addresses.
* All instructions are 32-bit long, must be aligned.
* $sp, $fp and $ra are used to manage activation records and function calls/returns. The results of integer-valued function are returned in $v0.