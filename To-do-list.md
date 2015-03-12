1. Handle passing the arguments to main() elegant.
2. Refactor optimization code, produce better comments.
3. Optimize ```y = x * 1``` ---> ```y = x```.
4. Optimize ```y = x * 4``` ---> ```y = x << 2``` and ```y = x / 4``` ---> ```y = x >> 2```.