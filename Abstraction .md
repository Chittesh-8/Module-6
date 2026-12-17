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
