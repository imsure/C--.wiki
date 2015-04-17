1. Handle passing the arguments to main() elegant.
2. Refactor optimization code, produce better comments.
3. Optimize ```y = x * 1``` ---> ```y = x```.
4. Optimize ```y = x * 4``` ---> ```y = x << 2``` and ```y = x / 4``` ---> ```y = x >> 2```.

## Bugs to fix

In the MIPS code generated for simple_while.c after register allocation, _tvar1 and _tvar2 are allocated with the same register $11, but they shouldn't! We need to first check if their live ranges are identified correctly, then to see if graph coloring algorithm is correct.

Problem also occurred for mix_while_cond.c, mix_for_while_cond.c, hopefully it is the same as simple_while.c.

## interesting test cases for cse
test78.c