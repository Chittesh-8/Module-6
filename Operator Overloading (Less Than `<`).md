# 4. Python OOP: Operator Overloading (Less Than `<`)

## 🎯 Aim
To write a Python program that demonstrates **operator overloading** by overloading the **less than (`<`)** operator using a custom class.

## 🧠 Algorithm
1. Create class `A` with `__init__()` initializing `a`.
2. Overload `__lt__()` to compare `self.a < o.a`.
3. Instantiate `ob1` and `ob2` and print `ob1 < ob2`.

## 💻 Program
```py
class A:
    def __init__(self, a):
        self.a=a
    def __lt__(self, o):
        if self.a < o.a:
            return "ob1 is less than ob2"
        else:
            return "ob2 is less than ob1"

ob1=A(2)
ob2=A(3)
print(ob1 < ob2)
```

## Output
![Output](images/m6_p4.png)

## Result
Successfully demonstrated **Operator Overloading** for `<` in Python.
