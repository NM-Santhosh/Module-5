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
1. Create base class `Details` with common attributes (`name`, `age`) and methods (`getName()`, `getAge()`).
2. Create `Employee` class extending `Details`, adding employee-specific data (`employee_id`, `department`) and `getEmployeeDetails()`.
3. Create `Patient` class extending `Details`, adding patient-specific data (`patient_id`, `disease`) and `getPatientDetails()`.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
```python
class Details:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def getName(self):
        return self.name

    def getAge(self):
        return self.age


class Employee(Details):
    def __init__(self, name, age, employee_id, department):
        super().__init__(name, age)
        self.employee_id = employee_id
        self.department = department

    def getEmployeeDetails(self):
        print("\n--- Employee Details ---")
        print(f"Name: {self.getName()}")
        print(f"Age: {self.getAge()}")
        print(f"Employee ID: {self.employee_id}")
        print(f"Department: {self.department}")


class Patient(Details):
    def __init__(self, name, age, patient_id, disease):
        super().__init__(name, age)
        self.patient_id = patient_id
        self.disease = disease

    def getPatientDetails(self):
        print("\n--- Patient Details ---")
        print(f"Name: {self.getName()}")
        print(f"Age: {self.getAge()}")
        print(f"Patient ID: {self.patient_id}")
        print(f"Disease: {self.disease}")


# Input for Employee
emp_name = input("Enter employee name: ")
emp_age = int(input("Enter employee age: "))
emp_id = input("Enter employee ID: ")
emp_dept = input("Enter department: ")

employee = Employee(emp_name, emp_age, emp_id, emp_dept)

# Input for Patient
pat_name = input("\nEnter patient name: ")
pat_age = int(input("Enter patient age: "))
pat_id = input("Enter patient ID: ")
pat_disease = input("Enter disease: ")

patient = Patient(pat_name, pat_age, pat_id, pat_disease)

# Display details
employee.getEmployeeDetails()
patient.getPatientDetails()
```

## Sample Output
```text
Enter employee name: Santhosh
Enter employee age: 24
Enter employee ID: E101
Enter department: IT

Enter patient name: Kavya
Enter patient age: 32
Enter patient ID: P205
Enter disease: Viral Fever

--- Employee Details ---
Name: Santhosh
Age: 24
Employee ID: E101
Department: IT

--- Patient Details ---
Name: Kavya
Age: 32
Patient ID: P205
Disease: Viral Fever
```
