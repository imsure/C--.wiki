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

## Simple arithmetic - array variables
```C
char y[5];

extern void print_int (int n);
extern void print_string (char s[]);

void main(void)
{
  int x[5];

  int u;

  x[0] = 0;  y[0] = 1;
  x[1] = 1;  y[1] = 2;
  x[2] = 2;  y[2] = 3;
  x[3] = 3;  y[3] = 4;
  x[4] = 4;  y[4] = 55;

  u = x[0]+y[0];
  u = x[1]+u;
  u = y[u]*x[3];
  u = u/x[2];
  u = y[u] - x[0];
  print_int(u);
  print_string("\n");
}
```
```
main:
	Enter main 
	_tvar0 = 0 
	_tvar0 = _tvar0 * 4 
	_taddr0 = x + _tvar0
	_tvar0 = 0 
	*_taddr0(int) = _tvar0 
	_tvar0 = 0 
	_tvar0 = _tvar0 * 1 
	_taddr1 = y + _tvar0
	_tvar0 = 1 
	*_taddr1(char) = _tvar0 
	_tvar0 = 1 
	_tvar0 = _tvar0 * 4 
	_taddr2 = x + _tvar0
	_tvar0 = 1 
	*_taddr2(int) = _tvar0 
	_tvar0 = 1 
	_tvar0 = _tvar0 * 1 
	_taddr3 = y + _tvar0
	_tvar0 = 2 
	*_taddr3(char) = _tvar0 
	_tvar0 = 2 
	_tvar0 = _tvar0 * 4 
	_taddr4 = x + _tvar0
	_tvar0 = 2 
	*_taddr4(int) = _tvar0 
	_tvar0 = 2 
	_tvar0 = _tvar0 * 1 
	_taddr5 = y + _tvar0
	_tvar0 = 3 
	*_taddr5(char) = _tvar0 
	_tvar0 = 3 
	_tvar0 = _tvar0 * 4 
	_taddr6 = x + _tvar0
	_tvar0 = 3 
	*_taddr6(int) = _tvar0 
	_tvar0 = 3 
	_tvar0 = _tvar0 * 1 
	_taddr7 = y + _tvar0
	_tvar0 = 4 
	*_taddr7(char) = _tvar0 
	_tvar0 = 4 
	_tvar0 = _tvar0 * 4 
	_taddr8 = x + _tvar0
	_tvar0 = 4 
	*_taddr8(int) = _tvar0 
	_tvar0 = 4 
	_tvar0 = _tvar0 * 1 
	_taddr9 = y + _tvar0
	_tvar0 = 55 
	*_taddr9(char) = _tvar0 
	_tvar0 = 0 
	_tvar0 = _tvar0 * 4 
	_taddr10 = x + _tvar0
	_tvar0 = 0 
	_tvar0 = _tvar0 * 1 
	_taddr11 = y + _tvar0
	_tvar0 = *_taddr10(int) + *_taddr10(int) 
	u = _tvar0 
	_tvar0 = 1 
	_tvar0 = _tvar0 * 4 
	_taddr12 = x + _tvar0
	_tvar0 = *_taddr12(int) + u
	u = _tvar0 
	_tvar0 = u * 1 
	_taddr13 = y + _tvar0
	_tvar0 = 3 
	_tvar0 = _tvar0 * 4 
	_taddr14 = x + _tvar0
	_tvar0 = *_taddr13(char) * *_taddr13(char) 
	u = _tvar0 
	_tvar0 = 2 
	_tvar0 = _tvar0 * 4 
	_taddr15 = x + _tvar0
	_tvar0 = u /
	u = _tvar0 
	_tvar0 = u * 1 
	_taddr16 = y + _tvar0
	_tvar0 = 0 
	_tvar0 = _tvar0 * 4 
	_taddr17 = x + _tvar0
	_tvar0 = *_taddr16(char) - *_taddr16(char) 
	u = _tvar0 
	Param u 
	Call print_int  1 
	_tstr0 = "\n"
	Param _tstr0 
	Call print_string  1 
	Return 
```

## Simple if condition
```C
extern void print_int (int n);
extern void print_string (char s[]);

void main(void)
{
  int x, y, res1, res2;

  if (1 > 0)
    res1 = 1111;
  else
    res1 = 2222;
  x = 1;
  y = -1;
  if (x > y)
    res2 = 3333;
  else
    res2 = 4444;
  print_int(res1);
  print_string("\n");
  print_int(res2);
  print_string("\n");
}
```
```
main:
	Enter main 
	_tvar0 = 1 
	_tvar1 = 0 
	if ( _tvar0 > _tvar1 ) goto _L0
	goto _L1
_L0:
	_tvar2 = 1111 
	res1 = _tvar2 
	goto _L2
_L1:
	_tvar2 = 2222 
	res1 = _tvar2 
_L2:
	_tvar2 = 1 
	x = _tvar2 
	_tvar2 = 1 
	_tvar3 = -_tvar2 
	y = _tvar3 
	if ( x > y ) goto _L3
	goto _L4
_L3:
	_tvar2 = 3333 
	res2 = _tvar2 
	goto _L5
_L4:
	_tvar2 = 4444 
	res2 = _tvar2 
_L5:
	Param res1 
	Call print_int  1 
	_tstr0 = "\n"
	Param _tstr0 
	Call print_string  1 
	Param res2 
	Call print_int  1 
	_tstr1 = "\n"
	Param _tstr1 
	Call print_string  1 
	Return 
```

## Simple loop - while
```C
int i;

extern void print_int (int n);
extern void print_string (char s[]);

void main(void)
{
  i = 0;
  while (i < 100) {
    print_int(i);
  print_string("\n");
    i = i+i+1;
  }
}
```
```
main:
	Enter main 
	_tvar0 = 0 
	i = _tvar0 
	goto _L1
_L0:
	Param i 
	Call print_int  1 
	_tstr0 = "\n"
	Param _tstr0 
	Call print_string  1 
	_tvar1 = i + i
	_tvar2 = 1 
	_tvar1 = _tvar1 + _tvar2
	i = _tvar1 
_L1:
	_tvar0 = 100 
	if ( i < _tvar0 ) goto _L0
	goto _L2
_L2:
	Return 
```