## Empty function
```C
void main(void) {}
```

```
main:
	Enter main 
	Return 
```

## Simple arithmetic - scalar variables
```C
int x;
char y;
int z;
char u;

extern void print_int (int n);
extern void print_string (char s[]);

void main(void)
{
  x = 345;
  y = 10;
  x = x-y;
  y = -2;
  x = x+y;
  z = x/y;
  u = z*y;
  print_int(x);
  print_string("\n");
  print_int(y);
  print_string("\n");
  print_int(z);
  print_string("\n");
  print_int(u);
  print_string("\n");
}
```
```
main:
	Enter main 
	_tvar0 = 345 
	x = _tvar0 
	_tvar0 = 10 
	y = _tvar0 
	_tvar0 = x - y
	x = _tvar0 
	_tvar0 = 2 
	_tvar1 = -_tvar0 
	y = _tvar1 
	_tvar0 = x + y
	x = _tvar0 
	_tvar0 = x / y
	z = _tvar0 
	_tvar0 = z * y
	u = _tvar0 
	Param x 
	Call print_int  1 
	_tstr0 = "\n"
	Param _tstr0 
	Call print_string  1 
	Param y 
	Call print_int  1 
	_tstr1 = "\n"
	Param _tstr1 
	Call print_string  1 
	Param z 
	Call print_int  1 
	_tstr2 = "\n"
	Param _tstr2 
	Call print_string  1 
	Param u 
	Call print_int  1 
	_tstr3 = "\n"
	Param _tstr3 
	Call print_string  1 
	Return 
```