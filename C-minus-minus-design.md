## Functions
Use an explicit runtime stack.
Each activation record (stack frame) needs to hold:
- all its parameters (left to right/right to left)
- all its local variables
- all temp variables introduced by TAC generator.

Some low level