[Please Create](https://platform.openai.com/playground) a study guide for an advanced python class focused on object oriented programming. I will list below topics that should be covered, however, please add anything you deem important to my list. Additionally, include a code snippit that may help with explaining any topics. 

Please also format your response into markdown text.

## Topics
- structure of objects
- classes
- methods (and __ methods)
- instance/class variables
- class/static methods
- inheritance
- functions that use the named arguments from Classes 
- Duck Typing 
- Polymorphism
- Abstraction
- Encapsulation 
- Exception Handling 


## Structure of Objects
Objects are collections of data and functions that operate on those data. They provide a way to package data and functions that work on that data. 

## Classes
Classes are structures that define objects. They are the blueprint for objects and are used to create them. Classes define characteristics of objects, such as attributes and methods. 

Example: 
```python
class Person: 
    def __init__(self, name, age): 
        self.name = name 
        self.age = age 
    
    def say_hello(self): 
        print("Hello, my name is {} and I am {} years old".format(self.name, self.age))
        
p = Person("John", 25) 
p.say_hello() 
# Output: "Hello, my name is John and I am 25 years old"
```

## Methods (and __ Methods)
Methods are functions that are associated with a class. They are called on objects created from the class. 

__ Methods are special methods in Python that are used to define the behavior of certain operations on objects. They are also known as dunder methods. 

Example: 
```python
class Person: 
    def __init__(self, name, age): 
        self.name = name 
        self.age = age 
    
    def __str__(self):
        return "Name: {}, Age: {}".format(self.name, self.age) 

p = Person("John", 25) 
print(p) 
# Output: "Name: John, Age: 25"
```

## Instance/Class Variables
Instance variables are variables that belong to an instance of a class. They are created when an object is instantiated and are accessible only to that object. 

Class variables are variables that belong to the class. They are shared among all instances of the class and are accessible to all of them. 

Example: 
```python
class Person: 
    count = 0 
    
    def __init__(self, name, age):
        Person.count += 1 
        self.name = name 
        self.age = age 

p1 = Person("John", 25) 
p2 = Person("Alice", 30) 

print(Person.count) 
# Output: 2
```

## Class/Static Methods
Class methods are methods that are associated with a class and are called on the class itself rather than on an instance of the class.

Static methods are methods that are associated with a class but do not have access to the class or its instance variables. 

Example: 
```python
class Person: 
    count = 0 
    
    def __init__(self, name, age):
        Person.count += 1 
        self.name = name 
        self.age = age 
    
    @classmethod
    def get_count(cls):
        return cls.count 
    
    @staticmethod
    def say_hello():
        print("Hello!") 

Person.say_hello() 
# Output: "Hello!"
```

## Inheritance 
Inheritance is the process of creating a new class from an existing class. The new class inherits the properties and behaviors of the existing class. 

Example: 
```python
class Person: 
    def __init__(self, name, age): 
        self.name = name 
        self.age = age 
    
    def say_hello(self): 
        print("Hello, my name is {} and I am {} years old".format(self.name, self.age))

class Student(Person):
    def __init__(self, name, age, major): 
        super().__init__(name, age) 
        self.major = major 

s = Student("John", 25, "Computer Science") 
s.say_hello() 
# Output: "Hello, my name is John and I am 25 years old"
```

## Functions that use Named Arguments from Classes 
Functions can use named arguments from classes. This allows functions to use the attributes of the class as arguments. 

Example: 
```python
class Person: 
    def __init__(self, name, age): 
        self.name = name 
        self.age = age 

def greet(person): 
    print("Hello, my name is {} and I am {} years old".format(person.name, person.age))

p = Person("John", 25) 
greet(p) 
# Output: "Hello, my name is John and I am 25 years old"
```

## Duck Typing 
Duck typing is a type of type checking in Python where an object's methods and properties determine the type, instead of its class. This means that objects of different classes can be treated in the same way if they have the same methods and properties. 

Example: 
```python
class Cat: 
    def make_sound(self):
        print("Meow!") 
        
class Dog: 
    def make_sound(self):
        print("Woof!") 

def make_animal_sound(animal): 
    animal.make_sound() 
    
c = Cat() 
d = Dog() 

make_animal_sound(c) 
# Output: "Meow!"

make_animal_sound(d)
# Output: "Woof!"
```

## Polymorphism 
Polymorphism is the ability of an object to take on multiple forms. In Python, this means that objects of different classes can be treated in the same way. 

Example: 
```python
class Cat: 
    def make_sound(self):
        print("Meow!") 
        
class Dog: 
    def make_sound(self):
        print("Woof!") 

def make_animal_sound(animal): 
    animal.make_sound() 
    
animals = [Cat(), Dog()] 

for animal in animals: 
    make_animal_sound(animal) 
# Output: 
# "Meow!"
# "Woof!"
```

## Abstraction 
Abstraction is the process of hiding the implementation details of an object and only exposing its functionality. This allows the code to be more maintainable, as the details of the implementation can be changed without affecting how the object is used. 

Example: 
```python
class Person: 
    def __init__(self, name, age): 
        self.name = name 
        self.age = age 
    
    def say_hello(self): 
        print("Hello, my name is {} and I am {} years old".format(self.name, self.age))
    
def greet(person): 
    person.say_hello() 

p = Person("John", 25) 
greet(p) 
# Output: "Hello, my name is John and I am 25 years old"
```

## Encapsulation 
Encapsulation is the process of wrapping data and functions together in a single unit. This allows the data to be accessed and manipulated only through the functions associated with the object. 

Example: 
```python
class Person: 
    def __init__(self, name, age): 
        self.__name = name 
        self.__age = age 
    
    def get_name(self): 
        return self.__name 
    
    def get_age(self): 
        return self.__age 
    
p = Person("John", 25) 
print(p.get_name()) 
# Output: "John"

print(p.get_age())
# Output: 25
```

## Exception Handling 
Exception handling is a way to handle errors that may occur during the execution of a program. It allows the program to continue to run even if an error occurs. 

Example: 
```python
try: 
    x = int(input("Enter a number: ")) 
except ValueError: 
    print("Not a valid number!") 
```