# Payroll Management System in Java

## Project Description
The Payroll Management System is a Java-based mini project used to manage employee salary details. It calculates HRA, DA, PF, Gross Salary and Net Salary.

## Features
- Enter Employee ID
- Enter Employee Name
- Enter Basic Salary
- Calculate HRA
- Calculate DA
- Calculate PF
- Calculate Gross Salary
- Calculate Net Salary

## Technologies Used
- Java
- Scanner Class
- Object-Oriented Programming (OOP)

## Java Program

```java
import java.util.Scanner;

class Employee {
    int id;
    String name;
    double basicSalary;

    Employee(int id, String name, double basicSalary) {
        this.id = id;
        this.name = name;
        this.basicSalary = basicSalary;
    }

    void displaySalary() {
        double hra = basicSalary * 0.20;
        double da = basicSalary * 0.10;
        double pf = basicSalary * 0.12;

        double grossSalary = basicSalary + hra + da;
        double netSalary = grossSalary - pf;

        System.out.println("\n--- Employee Payroll Details ---");
        System.out.println("Employee ID: " + id);
        System.out.println("Employee Name: " + name);
        System.out.println("Basic Salary: " + basicSalary);
        System.out.println("HRA: " + hra);
        System.out.println("DA: " + da);
        System.out.println("PF: " + pf);
        System.out.println("Gross Salary: " + grossSalary);
        System.out.println("Net Salary: " + netSalary);
    }
}

public class PayrollManagementSystem {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.println("PAYROLL MANAGEMENT SYSTEM");

        System.out.print("Enter Employee ID: ");
        int id = sc.nextInt();
        sc.nextLine();

        System.out.print("Enter Employee Name: ");
        String name = sc.nextLine();

        System.out.print("Enter Basic Salary: ");
        double salary = sc.nextDouble();

        Employee emp = new Employee(id, name, salary);
        emp.displaySalary();

        sc.close();
    }
}
```

## Sample Output

```text
PAYROLL MANAGEMENT SYSTEM

Enter Employee ID: 101
Enter Employee Name: Ravi
Enter Basic Salary: 25000

--- Employee Payroll Details ---
Employee ID: 101
Employee Name: Ravi
Basic Salary: 25000.0
HRA: 5000.0
DA: 2500.0
PF: 3000.0
Gross Salary: 32500.0
Net Salary: 29500.0
```

## Salary Calculation
- HRA = 20% of Basic Salary
- DA = 10% of Basic Salary
- PF = 12% of Basic Salary
- Gross Salary = Basic Salary + HRA + DA
- Net Salary = Gross Salary - PF

## How to Run
1. Save the file as PayrollManagementSystem.java.
2. Compile using `javac PayrollManagementSystem.java`.
3. Run using `java PayrollManagementSystem`.

## Author
Java Mini Project

## Project Status
Completed
