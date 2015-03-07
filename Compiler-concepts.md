## Runtime environment
A runtime environment is a set of data structures maintained at runtime to implement high-level programming structures (like _function calls, objects, dynamic typing, exceptions_). For example, _stack_ is used to implement function calls, _heap_ is used to manage dynamically allocated area. 

## Stack
Function calls are often implemented using a stack of _activation records_ (a.k.a _stack frames_).
Calling a function pushes a new activation record (create a new stack frame) onto the stack.
Returning from a function pops the current activation record (delete a stack frame) from the stack.

_Note_ that **coroutinues** (like python generator) cannot be implemented purely by a runtime stack!

## Formal parameter/Actual parameter
_Formal parameter_: 
the identifier used in a function to stand for the value that is passed into the method by a caller.

_Actual parameter_: 
the actual value that is passed into the method by a caller.

## Peephole optimization
In compiler theory, peephole optimization is a kind of optimization performed over a very small set of instructions in a segment of generated code. The set is called a "peephole" or a "window". It works by recognizing sets of instructions that can be replaced by shorter or faster sets of instructions.