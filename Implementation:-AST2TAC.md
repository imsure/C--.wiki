The implementation details for constructing _Three Address Code_ from _Abstract Syntax Tree_.

## Algorithm for how to reuse temp

1. Keep a global counter ```tmp_counter```, initialized to 0.
2. In the ```newtmp()``` function, for each creation of tmp variable, return ```$(tmp_counter)```