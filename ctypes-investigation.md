It is sometimes hard to know how to configure ctypes. Here is some C and Python code to help investigate:

``` C
#include <stdio.h>
#include <string.h>

int foo(void)
{
    puts("From the shared library!");
    return 0;
}

int take_char_array(char c[])
{
    if (!strcmp(c, "Testing!")) {
        return 1;
    }
    printf("string == '%s'\n", c);
    return 0;
}

int ivi_dance(int s, char c[])
{
    if (s == 0) {
        return strlen("42 is the answer to the ultimate question.");
    }
    strcpy(c, "42 is the answer to the ultimate question.");
    return 0;
}


int fixed(int s, char c[])
{
    strncpy(c, "43 is better!", s);
    return 0;
}

int float_array(int s, float f[])
{
    for (int i = 0; i < s; i++) {
        f[i] = i * .42;
    }
    return 0;
}

```

``` python
import ctypes

lib = ctypes.CDLL('/mnt/d/GitHub/nimi-python/libctype_test.so')

ViChar = ctypes.c_char
ViInt32 = ctypes.c_long
ViReal32 = ctypes.c_float

lib.take_char_array.argtypes = [ctypes.POINTER(ViChar)]
lib.take_char_array.restype = ViInt32

s_string1 = "Testing!"
b_string1 = s_string1.encode('ascii')

r = lib.take_char_array(b_string1)
print(r)


lib.ivi_dance.argtypes = [ViInt32, ctypes.POINTER(ViChar)]
lib.ivi_dance.restype = ctypes.c_long

r = lib.ivi_dance(0, None)
print(r)

v_string1 = (ViChar * r)()

r = lib.ivi_dance(r, v_string1)
b_string2 = v_string1.value
s_string2 = b_string2.decode('ascii')
print(s_string2)


lib.fixed.argtypes = [ViInt32, ctypes.POINTER(ViChar)] 
lib.fixed.restype = ViInt32

s = 100
v_string1 = (ViChar * s)()
r = lib.fixed(s, v_string1)
b_string3 = v_string1.value
s_string3 = b_string3.decode('ascii')
print(s_string3)

lib.float_array.argtypes = [ViInt32, ctypes.POINTER(ViReal32)] 
lib.float_array.restype = ViInt32

s = 12
float_array = (ViReal32 * s)()
print(float_array)
print(type(float_array))
r = lib.float_array(s, float_array)
print(float_array)
print(type(float_array))
print(len(float_array))
for i in float_array:
    print(i)
    print(type(i))

```

```
gcc -c -Wall -Werror -fpic test.c && gcc -shared -o libctype_test.so test.o && python3 test.py && python test.py
```