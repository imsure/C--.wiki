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

![C-- logical stack frame](https://raw.githubusercontent.com/imsure/C--/master/imgs/stack-frame-logcial-layout.svg)