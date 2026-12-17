# 5. Python OOP: Polymorphism with Classes

## 🎯 Aim
To create two classes `Beans` and `Mango` and a generic function `func(obj)` demonstrating **polymorphism**.

## 🧠 Algorithm
1. Create `Beans` and `Mango` classes each with `type()` and `color()` methods.
2. Define `func(obj)` calling `obj.type()` and `obj.color()`.
3. Instantiate both classes and pass them to `func()`.

## 💻 Program
```py
class Beans:
    def type(self):
        print("Vegetable")
    def color(self):
        print("Green")

class Mango:
    def type(self):
        print("Fruit")
    def color(self):
        print("Yellow")

def func(obj):
    obj.type()
    obj.color()

obj_beans=Beans()
obj_mango=Mango()
func(obj_beans)
func(obj_mango)
```

## Output
![Output](images/m6_p5.png)

## Result
Successfully demonstrated **Polymorphism** with classes in Python.
