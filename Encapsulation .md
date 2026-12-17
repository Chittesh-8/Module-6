# 2. Python OOP: Encapsulation with Private Members

## 🎯 Aim
To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

## 🧠 Algorithm
1. Create a class `Rectangle` with private attributes `__length` and `__breadth`.
2. Initialize them in `__init__()` and print them from within the class.
3. Instantiate the `Rectangle` object.

## 💻 Program
```py
class Rectangle:
    def __init__(self):
        self.__length=5
        self.__breadth=3
        print(self.__length)
        print(self.__breadth)

rect=Rectangle()
```

## Output
![Output](images/m6_p2.png)

## Result
Successfully implemented **Encapsulation** in Python using private member variables.
