## MIPS architecture

* Stack grows from high addresses towards low addresses. $sp points to the top of stack, with the next available work at 4($sp)
* Load/Store architecture. Arithmetic instructions typically operate only on registers.
* Memory is byte addressable, with 32-bit addresses.
* All instructions are 32-bit long, must be aligned.
* $sp, $fp and $ra are used to manage activation records and function calls/returns. The results of integer-valued function are returned in $v0.

## Stack layout
To be filled soon.

## TAC2MIPS translation
### Identifiers and labels
Global identifiers and labels in the source program will be mapped to the same identifiers in assembly code. Namely they can be accessed directly via names.

Local variables will not be mapped to identifiers, but will be accessed via displacements off the frame pointer ($fp).

For string constants, they should be accessed via labels in the global data section. Since in TAC generator, we have assigned each string constant to a global tmp variable (with type of t_Tmp_Str), we just need to put that label with its associated string constant to ```.data``` section. 

### ```.text``` and ```.data``` sections
They can be intermixed, as long as proper alignment is applied.

### Size conversion
Load a 1-byte char at address _addr_ into a 32-bit value (sign-extended) in register (no 8-bit register exists!) _reg_:
```mips
lb reg, addr
```

Store a 32-bit value in register _reg_ into a 1-byte char variable at address _addr_:
```mips
sb reg, addr
```

Note _addr_ does not need to be a 4-byte aligned address, but if we use ```lw``` or ```sw```, it must be!

### Accessing memory

#### Globals
Access directly via names.

#### Locals
##### Formal parameters (arguments to be passed to callee)
All parameters are passed on stack left to right (1st to N_th). The N_th parameter to a function can be accessed from within the called function as ```k($fp)``` where ```k=4n+4```. This is because in our stack, we put actual parameters at higher addresses thant $fp, so we use positive offsets from $fp. The reason for ```4n+4``` is that we need to skip saved old $fp and $ra values which are stored just above $fp. 

Note that even char variable is passed as an integer value, we need to necessary int->char conversion.

##### local/tmp variables
To access a local variable at displacement _k_ from $fp, we use ```-k($fp)``` since it is at lower address than $fp, so we use negative offset.

Question: 