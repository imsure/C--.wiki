The implementation details for constructing _Three Address Code_ from _Abstract Syntax Tree_.

## Algorithm for reusing temp varibables

1. Keep a global counter ```tmp_counter```, initialized to 0.
2. In the ```newtmp()``` function, first look up the local symbol table to see if tmp variable ```$(tmp_counter)``` already exists, if so, return ```$(tmp_counter)```, otherwise, create a tmp variable ```$(tmp_counter)```, then increment ```tmp_counter``` by one. 
3. Whenever a tmp variable is used as an operand (appeared on the LHS), increment ```tmp_counter``` by one, because each temporary name will be assigned and used exactly once, which is true in the majority of cases.