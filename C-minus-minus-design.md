# Architecture

```Front End``` generates abstract syntax tree (AST) for each function, then this AST is passed to ```TAC Generator``` to generate TAC for this function, then generated TAC is passed to ```MIPS Assembly Code Generator``` to generate MIPS assembly. 

# Functions
Use an explicit runtime stack.
Each activation record (stack frame) needs to hold:
- all its parameters (left to right/right to left);
- all its local variables;
- all temp variables introduced by TAC generator.

Some low level details:
- where do these variable go? (TAC generator needs to assign a position to them, that is, an offset to frame pointer $fp.)
- who allocates space for them? (MIPS code generator)

In general, the **logical** layout of a C-- stack frame is set up by TAC generator. The **physical** layout is created by MIPS code generator,
- based on the **logical** layout;
- includes $fp, $sp, caller saved registers, etc.

## An Logical C-- Stack Frame
This is how it looks like.
![C-- logical stack frame](https://github.com/imsure/C--/blob/master/imgs/stack-frame-logcial-layout.png)

## C-- Function Calling Convention
- Caller responsible for pushing and popping stack space for callee's parameters (why? Only caller has the information of the actual parameters, it knows what value to pass);
- Callee responsible for only pushing and popping space for its own locals and temps.
- a parameter is either passed by the copy of the value of the parameter specified or by the reference to the value specified by the parameter (this can only be an array).