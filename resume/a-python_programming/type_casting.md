# Type Casting

## int
```py
# int
# Converts a compatible value into an integer.

a = int(10.8)
b = int("100")
c = int(True)

print(a)
print(b)
print(c)

'''
┌──(kali㉿localhost)-[~/…/7th_sem/placement/skills/a-python_programming]
└─$ python d3vil.py
10
100
1

'''
```

## float

```py
# 2. float
# Convets a compatible value into a floating-point number. 

a = float(10)
b = float("20.6")
c = float(True)

print(a)
print(b)
print(c)

'''
┌──(kali㉿localhost)-[~/…/7th_sem/placement/skills/a-python_programming]
└─$ python d3vil.py
10.0
20.6
1.0

'''
```

## str
```py
# str
# Converts a value into a string.

a = str(10)
b = str(10.5)
c = str(True)

print(type(a), "", a)
print(type(b), "", b)
print(type(c), "", c)

'''
┌──(kali㉿localhost)-[~/…/7th_sem/placement/skills/a-python_programming]
└─$ python d3vil.py
<class 'str'>  10
<class 'str'>  10.5
<class 'str'>  True

'''

```

## Boolean
```py
# bool
# Converts a value into a Boolean (True of False)

a = bool(1)
b = bool(0)
c = bool("")
d = bool("Hello")
e = bool([])

print(type(a), "", a) # True
print(type(b), "", b) # False
print(type(c), "", c) # False
print(type(d), "", d) # True
print(type(e), "", e) # Fals3

'''                                                          
┌──(kali㉿localhost)-[~/…/7th_sem/placement/skills/a-python_programming]
└─$ python d3vil.py
<class 'bool'>  True
<class 'bool'>  False
<class 'bool'>  False
<class 'bool'>  True
<class 'bool'>  False

'''
```

## Complex

```py
# Complex 
# Converts a compitable number or string into a complex number.

a = complex(10)
b = complex(10,5)
c = complex("3+4j")

print(type(a), "", a)
print(type(b), "", b)
print(type(c), "", c)

'''
┌──(kali㉿localhost)-[~/…/7th_sem/placement/skills/a-python_programming]
└─$ python d3vil.py
<class 'complex'>  (10+0j)
<class 'complex'>  (10+5j)
<class 'complex'>  (3+4j)

'''
```

## List
```py
# list
# Converts an iterable into a list.

a = list("Python")
b = list({10, 20, 30})
c = list((1, 2, 3))

print(type(a), "", a)
print(type(b), "", b)
print(type(c), "", c)

'''
┌──(kali㉿localhost)-[~/…/7th_sem/placement/skills/a-python_programming]
└─$ python d3vil.py
<class 'list'>  ['P', 'y', 't', 'h', 'o', 'n']
<class 'list'>  [10, 20, 30]
<class 'list'>  [1, 2, 3]

'''
```

## Tuple
```py
# tuple
# Converts an iterable into a tuple

a = tuple([10, 20, 30])
b = tuple("python")
c = tuple({1,2,3})

print(type(a), "", a)
print(type(b), "", b)
print(type(c), "", c)


'''
┌──(kali㉿localhost)-[~/…/7th_sem/placement/skills/a-python_programming]
└─$ python d3vil.py
<class 'tuple'>  (10, 20, 30)
<class 'tuple'>  ('p', 'y', 't', 'h', 'o', 'n')
<class 'tuple'>  (1, 2, 3)
                             
'''                             
```

## Set
```py
# set
# Converts an iterable into a set, Duplicates elements are removed

'''
Syntax      :   {}
Ordered     :   NO
Mutable     :   Yes
Duplicate   :   No
Indexing    :   Not Supported

'''

a = set([10, 20, 20, 30])
b = set("hello")

print(type(a), "", a)
print(type(b), "", b)

'''
┌──(kali㉿localhost)-[~/…/7th_sem/placement/skills/a-python_programming]
└─$ python d3vil.py
<class 'set'>  {10, 20, 30}
<class 'set'>  {'h', 'e', 'o', 'l'}

'''
```




