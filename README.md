## CHITTESH R (26018514)

# 1. Python OOP: Abstract Class & Method Example

## 🎯 Aim
To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement it in `Rectangle` and `Circle`.

## 🧠 Algorithm
1. Import `ABC` and `abstractmethod` from `abc`.
2. Create abstract class `Shape` with `calculate_area()`.
3. Implement `Rectangle` and `Circle` subclasses overriding `calculate_area()`.
4. Instantiate both and print their areas.

## 💻 Program
```py
from abc import ABC, abstractmethod
class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass

class Rectangle(Shape):
    length=5
    breadth=3
    def calculate_area(self):
        return self.length*self.breadth

class Circle(Shape):
    radius=4
    def calculate_area(self):
        return 3.14*self.radius*self.radius

rec=Rectangle()
cir=Circle()
print("Area of rectangle:", rec.calculate_area())
print("Area of circle:", cir.calculate_area())
```

## Output
![Output](images/m6_p1.png)

## Result
Successfully implemented **Abstraction** in Python using `ABC` and `@abstractmethod`.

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
