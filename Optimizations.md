## Peephole Optimization

The [TAC generator](https://github.com/imsure/C--/blob/master/FrontEnd/TAC_generator.c) works in a simple and straightforward way such that it generates a lot of redundancies which can be optimized by peephole optimization.

### Optimizing constant assignment

The following constant assignment in C--:
```C
x = 5
```
will be translated into following TACs:
```
_tvar0 = 5
x = _tvar0
```

We can optimize this into ```x = 5``` directly without going through a redundant tmp variable.
This is done by function [collapse_constant_assg](https://github.com/imsure/C--/blob/master/FrontEnd/peephole_o1.c#L49) in [peephole_o1.c](https://github.com/imsure/C--/blob/master/FrontEnd/peephole_o1.c).
