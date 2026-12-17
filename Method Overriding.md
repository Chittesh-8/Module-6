# 3. Method Overriding-Fish and Shark Class Inheritance in Python

## 🎯 Aim
To write a Python program that demonstrates class inheritance by creating a parent class `Fish` and a child class `Shark` that overrides the `type` method.

## 🧠 Algorithm
1. Define `Fish` with `type()` printing `"fish"`.
2. Define `Shark(Fish)` overriding `type()` to print `"shark"`.
3. Create instances of both and call `type()` in a loop.

## 💻 Program
```py
class Fish:
    def type(self):
        print("fish")

class Shark(Fish):
    def type(self):
        print("shark")

obj_goldfish=Fish()
obj_hammerhead=Shark()
for obj in (obj_goldfish, obj_hammerhead):
    obj.type()
```

## Output
![Output](images/m6_p3.png)

## Result
Successfully demonstrated **Method Overriding** in Python.
