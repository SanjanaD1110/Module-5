# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
```
class Details:
    def __init__(self):
        self.name = input("Enter Name: ")
        self.age = int(input("Enter Age: "))

    def getName(self):
        return self.name

    def getAge(self):
        return self.age


class Employee(Details):
    def __init__(self):
        super().__init__()
        self.employee_id = input("Enter Employee ID: ")
        self.department = input("Enter Department: ")

    def getEmployeeDetails(self):
        print("\n--- Employee Details ---")
        print("Name:", self.getName())
        print("Age:", self.getAge())
        print("Employee ID:", self.employee_id)
        print("Department:", self.department)


class Patient(Details):
    def __init__(self):
        super().__init__()
        self.patient_id = input("Enter Patient ID: ")
        self.disease = input("Enter Disease: ")

    def getPatientDetails(self):
        print("\n--- Patient Details ---")
        print("Name:", self.getName())
        print("Age:", self.getAge())
        print("Patient ID:", self.patient_id)
        print("Disease:", self.disease)


print("Enter Employee Details:")
emp = Employee()

print("\nEnter Patient Details:")
pat = Patient()

emp.getEmployeeDetails()
pat.getPatientDetails()
```
## Sample Output
```
Enter Employee Details:
Enter Name: Rahul
Enter Age: 30
Enter Employee ID: EMP101
Enter Department: Engineering

Enter Patient Details:
Enter Name: Meera
Enter Age: 25
Enter Patient ID: PAT202
Enter Disease: Fever

--- Employee Details ---
Name: Rahul
Age: 30
Employee ID: EMP101
Department: Engineering

--- Patient Details ---
Name: Meera
Age: 25
Patient ID: PAT202
Disease: Fever
```
## Result
A Python program was successfully written and executed to demonstrate Hierarchical Inheritance, where both Employee and Patient inherit common attributes (name, age) and methods (getName(), getAge()) from the base class Details while adding and displaying their own specific details.
