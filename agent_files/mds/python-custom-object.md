# Python: Simple Custom Object

## 1. Declare (define the class)

```python
class Person:
    def __init__(self, name: str, age: int):
        self.name = name
        self.age = age

    def greet(self) -> str:
        return f"Hi, I'm {self.name}, age {self.age}."
```

| Element | Purpose |
|---|---|
| `class Person:` | Declares a new type named `Person` |
| `__init__` | Constructor; runs automatically on creation |
| `self` | Reference to the instance being created/used |
| `self.name = name` | Instance attribute assignment |
| `greet` | Instance method |

## 2. Initialize (create an instance)

```python
p = Person("Alice", 30)          # positional
q = Person(name="Bob", age=25)   # keyword
```

## 3. Use

```python
print(p.name)     # Alice
print(p.greet())  # Hi, I'm Alice, age 30.
p.age = 31        # modify attribute
```

## 4. Optional: Default Values

```python
class Person:
    def __init__(self, name: str, age: int = 0):
        self.name = name
        self.age = age

c = Person("Carol")  # age defaults to 0
```

## 5. Alternative: `dataclass` (auto-generates `__init__`, `__repr__`, `__eq__`)

```python
from dataclasses import dataclass

@dataclass
class Person:
    name: str
    age: int = 0

p = Person("Alice", 30)
print(p)  # Person(name='Alice', age=30)
```
