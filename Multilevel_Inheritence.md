# Multilevel Inheritance Example in Python

This Python project demonstrates the concept of **Multilevel Inheritance** to collect and display the **name**, **age**, and **location** of a person.

## 🎯 Aim

To write a Python program that uses multilevel inheritance to get and display a person’s name, age, and location.

## 🧠 Algorithm

1. **Parent Class**  
   - `__init__(name)` initializes the `name` attribute.  
   - `getName()` returns the `name`.

2. **Child Class (inherits Parent)**  
   - `__init__(name, age)` initializes `name` using `super()` and adds `age`.  
   - `getAge()` returns the `age`.

3. **Grandchild Class (inherits Child)**  
   - `__init__(name, age, location)` initializes `name` and `age` using `super()` and adds `location`.  
   - `getLocation()` returns the `location`.

4. **Input & Output**  
   - Take user input for name, age, and location.  
   - Create an instance of `Grandchild`.  
   - Print all details using class methods.

## Program
<img width="766" height="300" alt="736605464-79013a20-c066-42b2-9ec7-73fb034bc39b" src="https://github.com/user-attachments/assets/f7247df3-313d-4fcb-95a0-629d6cf68067" />


## Sample Output
<img width="600" height="181" alt="736605635-e116fc00-5828-4b56-b007-63297a530236" src="https://github.com/user-attachments/assets/0df98373-b2d3-4baa-a1a8-1ec48bfe32fe" />

## Result
Thus, the Pandas program to create and display a DataFrame with custom index labels was written and executed successfully, and the output was verified.
