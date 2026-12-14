## 1.1 what is python
Python is a high level, general purpose, interpreted programming lang. known for its simple syntax, and versatility.
<br>
Python was created by <ins>Guido van Rossum</ins> and first released in 1991.

- Python → Code → Interpreter → Execution
- C++ → Code → Compiler → Executable → Execution
<br>
-  Interpreter: Reads, translates and executes code through an interpreter/runtime.
<br>-  Compiler: Translates source code into machine code or another executable form before execution.


<br><br>
## Python Data Types – Examples

```python
# Numeric Types
a = 10       # int
b = 10.5     # float
c = 2 + 3j   # complex

print(type(a), "", a)  # Output: <class 'int'>  10
print(type(b), "", b)  # Output: <class 'float'>  10.5
print(type(c), "", c)  # Output: <class 'complex'>  (2+3j)


# String (str)
name = "xyz"
print(type(name), "", name)  # Output: <class 'str'>  xyz


# Boolean (bool)
is_student = True
print(type(is_student), "", is_student)  # Output: <class 'bool'>  True


# List
lst = ["a", "b", "c"]
print(type(lst), "", lst)  # Output: <class 'list'>  ['a', 'b', 'c']


# Tuple
tpl = (10, 20, 30)
print(type(tpl), "", tpl)  # Output: <class 'tuple'>  (10, 20, 30)


# Range
numbers = range(1, 6)
print(type(numbers), "", list(numbers))  # Output: <class 'range'>  [1, 2, 3, 4, 5]


# Dictionary
dic = {
    "name": "xyz",
    "age": 19
}
print(type(dic), "", dic)  # Output: <class 'dict'>  {'name': 'xyz', 'age': 19}


# Set
_set = {10, 20, 30}
print(type(_set), "", _set)  # Output: <class 'set'>  {10, 20, 30}


# Frozenset (Immutable version of a set)
_set01 = frozenset({40, 50, 60})
print(type(_set01), "", _set01)  # Output: <class 'frozenset'>  frozenset({40, 50, 60})


# None
x = None
print(type(x), "", x)  # Output: <class 'NoneType'>  None
```


<br><br>
## 2.3 Mutable vs Immutable Data Types

This is a very important concept in Python.

**Mutable:** Objects whose values can be changed after creation.

**Immutable:** Objects whose values cannot be changed after creation.

### Mutable vs Immutable Data Types

| Mutable | Immutable |
|---|---|
| `list` | `int` |
| `dict` | `float` |
| `set` | `complex` |
| `bytearray` | `str` |
|  | `tuple` |
|  | `bool` |
|  | `frozenset` |
|  | `bytes` |


<br>
### Difference Between List, Tuple, Set and Dictionary

| Feature | List | Tuple | Set | Dictionary |
|---|---|---|---|---|
| Syntax | `[]` | `()` | `{}` | `{key: value}` |
| Ordered | Yes | Yes | No | Yes |
| Mutable | Yes | No | Yes | Yes |
| Duplicates | Allowed | Allowed | Not Allowed | Keys: Not Allowed |
| Indexing | Supported | Supported | Not Supported | Accessed by Keys |
| Data Storage | Single Values | Single Values | Unique Values | Key-Value Pairs |

### Examples

**1. List**
```python
my_list = [10, 20, 30, 10]
print(my_list)
```

**2. Tuple**
```python
my_tuple = (10, 20, 30, 10)
print(my_tuple)
```

**3. Set**
```python
my_set = {10, 20, 30, 10}
print(my_set)
```

**4. Dictionary**
```python
my_dict = {"name": "Aashu", "age": 21}
print(my_dict)
```

### Key Points

- **List:** Ordered, mutable, and allows duplicate values.
- **Tuple:** Ordered, immutable, and allows duplicate values.
- **Set:** Unordered, mutable, and stores only unique values.
- **Dictionary:** Ordered, mutable, and stores data in key-value pairs. Keys must be unique.
