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

## Simple loop - for
```C
extern void print_int (int n);
extern void print_string (char s[]);

void main(void)
{
  int i, res;

  i = 0;
  res = 0;
  for ( ; i < 10; i = i+1)
    res = res+i;

  for (i = 0; i < 10; ) {
    res = res+i;
    i = i+1;
  }

  for (i = 0; ; i = i+1) {
    res = res+i;
    if (i > 10) {
      print_int(res);
  print_string("\n");
      return;
    }
  }
}
```
```
main:
	Enter main 
	_tvar0 = 0 
	i = _tvar0 
	_tvar0 = 0 
	res = _tvar0 
	goto _L1
_L0:
	_tvar1 = res + i
	res = _tvar1 
	_tvar1 = 1 
	_tvar1 = i + _tvar1
	i = _tvar1 
_L1:
	_tvar0 = 10 
	if ( i < _tvar0 ) goto _L0
	goto _L2
_L2:
	_tvar1 = 0 
	i = _tvar1 
	goto _L4
_L3:
	_tvar2 = res + i
	res = _tvar2 
	_tvar2 = 1 
	_tvar2 = i + _tvar2
	i = _tvar2 
_L4:
	_tvar1 = 10 
	if ( i < _tvar1 ) goto _L3
	goto _L5
_L5:
	_tvar2 = 0 
	i = _tvar2 
	goto _L7
_L6:
	_tvar2 = res + i
	res = _tvar2 
	_tvar2 = 10 
	if ( i > _tvar2 ) goto _L9
	goto _L10
_L9:
	Param res 
	Call print_int  1 
	_tstr0 = "\n"
	Param _tstr0 
	Call print_string  1 
	Return 
_L10:
	_tvar3 = 1 
	_tvar3 = i + _tvar3
	i = _tvar3 
_L7:
	goto _L6
_L8:
	Return 
```

## Simple function call
```C
int id(int x)
{
  return x;
}

extern void print_int (int n);
extern void print_string (char s[]);

void main(void)
{
  int n, f;

  f = 1;
  for (n = 7; n > 0; n = n-1)
    f = id(n)*f;
  print_int(f);
  print_string("\n");
}
```
```
main:
	Enter main 
	_tvar0 = 1 
	f = _tvar0 
	_tvar0 = 7 
	n = _tvar0 
	goto _L1
_L0:
	Param n 
	Call id  1 
	Retrieve _tvar1 
	_tvar1 = _tvar1 * f
	f = _tvar1 
	_tvar1 = 1 
	_tvar1 = n - _tvar1
	n = _tvar1 
_L1:
	_tvar0 = 0 
	if ( n > _tvar0 ) goto _L0
	goto _L2
_L2:
	Param f 
	Call print_int  1 
	_tstr0 = "\n"
	Param _tstr0 
	Call print_string  1 
	Return 
```

## Simple recursion
```C
int fact(int n)
{
  if (n == 0)
    return 1;
  else
    return n*fact(n-1);
}

extern void print_int (int n);
extern void print_string (char s[]);

void main(void)
{
  int x;

  x = fact(7);
  print_int(x);
  print_string("\n");
}
```
```
fact:
	Enter fact 
	_tvar0 = 0 
	if ( n == _tvar0 ) goto _L0
	goto _L1
_L0:
	_tvar1 = 1 
	Return _tvar1 
	goto _L2
_L1:
	_tvar3 = 1 
	_tvar3 = n - _tvar3
	Param _tvar3 
	Call fact  1 
	Retrieve _tvar2 
	_tvar3 = n * _tvar2
	Return _tvar3 
_L2:
	Return 

main:
	Enter main 
	_tvar5 = 7 
	Param _tvar5 
	Call fact  1 
	Retrieve _tvar4 
	x = _tvar4 
	Param x 
	Call print_int  1 
	_tstr0 = "\n"
	Param _tstr0 
	Call print_string  1 
	Return 
```

## Short circuit evaluation
```C
int flag;
int val;

int side_effect(int x)
{
  flag = -1;
  return x;
}

extern void print_int (int n);
extern void print_string (char s[]);

void main(void)
{
  int x, y, z;

  x = 3; y = 4; z = 5;
  flag = 1;
  val = 1234;

  if (x < y && y > z && side_effect(x) < z)
    x = x-1;
  if (flag < 0)
    val = 4321;
  if (x < y || y > z || side_effect(x) < z)
    x = x-1;
  if (flag < 0)
    val = 4321;
  val = x*val;

  print_int(val);
  print_string("\n");
}
```
```
side_effect:
	Enter side_effect 
	_tvar0 = 1 
	_tvar1 = -_tvar0 
	flag = _tvar1 
	Return x 

main:
	Enter main 
	_tvar0 = 3 
	x = _tvar0 
	_tvar0 = 4 
	y = _tvar0 
	_tvar0 = 5 
	z = _tvar0 
	_tvar0 = 1 
	flag = _tvar0 
	_tvar0 = 1234 
	val = _tvar0 
	if ( x < y ) goto _L3
	goto _L1
_L3:
	if ( y > z ) goto _L2
	goto _L1
_L2:
	Param x 
	Call side_effect  1 
	Retrieve _tvar0 
	if ( _tvar0 < z ) goto _L0
	goto _L1
_L0:
	_tvar1 = 1 
	_tvar1 = x - _tvar1
	x = _tvar1 
_L1:
	_tvar1 = 0 
	if ( flag < _tvar1 ) goto _L4
	goto _L5
_L4:
	_tvar2 = 4321 
	val = _tvar2 
_L5:
	if ( x < y ) goto _L6
	goto _L9
_L9:
	if ( y > z ) goto _L6
	goto _L8
_L8:
	Param x 
	Call side_effect  1 
	Retrieve _tvar2 
	if ( _tvar2 < z ) goto _L6
	goto _L7
_L6:
	_tvar3 = 1 
	_tvar3 = x - _tvar3
	x = _tvar3 
_L7:
	_tvar3 = 0 
	if ( flag < _tvar3 ) goto _L10
	goto _L11
_L10:
	_tvar4 = 4321 
	val = _tvar4 
_L11:
	_tvar4 = x * val
	val = _tvar4 
	Param val 
	Call print_int  1 
	_tstr0 = "\n"
	Param _tstr0 
	Call print_string  1 
	Return 
```