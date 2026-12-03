# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
--
<img width="1017" height="337" alt="image" src="https://github.com/user-attachments/assets/e8649f84-2306-42ba-abab-4f844203d929" />


```sql
ALTER TABLE customers
ADD COLUMN email TEXT ;
```

**Output:**
<img width="1232" height="306" alt="image" src="https://github.com/user-attachments/assets/62aed14c-648e-4a47-958c-c16963da6ddf" />

**Question 2**
---
<img width="1227" height="371" alt="image" src="https://github.com/user-attachments/assets/c70a22c5-fa4d-4568-bd5d-442a87d5f0ea" />


```sql
CREATE TABLE Attendance (
    AttendanceID INTEGER PRIMARY KEY,
    EmployeeID INTEGER,
    AttendanceDate DATE,
    Status TEXT CHECK (Status IN ('Present', 'Absent', 'Leave')),
    FOREIGN KEY (EmployeeID) REFERENCES Employees (EmployeeID)
);
```

**Output:**

<img width="1236" height="356" alt="image" src="https://github.com/user-attachments/assets/dc652899-64f9-4492-a8e6-af6f11a2c242" />


**Question 3**
---
<img width="1065" height="412" alt="image" src="https://github.com/user-attachments/assets/e5b302ed-1d0a-4d00-a6da-42350f4c683d" />


```sql
INSERT INTO Employee(EmployeeID,Name,Position,Department,Salary)
VALUES (2,  'John Smith', 'Developer',   'IT',          75000),
(3,           'Anna Bell' ,  'Designer' ,   'Marketing' ,  68000 );
```

**Output:**
<img width="1231" height="367" alt="image" src="https://github.com/user-attachments/assets/6c955bb9-ba31-4d0f-b815-7044cbbbe770" />


**Question 4**
---
<img width="1226" height="277" alt="image" src="https://github.com/user-attachments/assets/5133bd6e-58b8-443f-86c7-a1210d71a35f" />


```sql
INSERT INTO Products (ProductID,   Name,        Category)
VALUES (104,         'Tablet',      'Electronics');
```

**Output:**

<img width="1227" height="255" alt="image" src="https://github.com/user-attachments/assets/6d0d26e4-8cae-432b-a8f5-f4904ec3ffd2" />


**Question 5**
---
<img width="1181" height="375" alt="image" src="https://github.com/user-attachments/assets/6d42f46b-1320-48e0-94bd-12f5f7092ad3" />


```sql
ALTER TABLE Student_details
ADD COLUMN Date_of_birth Date;
```

**Output:**

<img width="1226" height="376" alt="image" src="https://github.com/user-attachments/assets/03762143-0f5b-4464-ad60-052588a43bb1" />

**Question 6**
---
<img width="1247" height="435" alt="image" src="https://github.com/user-attachments/assets/63adf629-822b-4063-8eb6-1a2a8caae263" />


```sql
CREATE TABLE Employees (
    EmployeeID INTEGER PRIMARY KEY,
    FirstName TEXT NOT NULL,
    LastName TEXT NOT NULL,
    Email TEXT UNIQUE,
    Salary REAL CHECK (Salary > 0),
    DepartmentID INTEGER,
    FOREIGN KEY (DepartmentID)
REFERENCES Departments (DepartmentID)
);
```

**Output:**

<img width="1215" height="427" alt="image" src="https://github.com/user-attachments/assets/65728a49-05df-4743-9b9d-b3d232bec333" />

**Question 7**
---
<img width="1122" height="352" alt="image" src="https://github.com/user-attachments/assets/00955661-4de5-4308-aff9-340fc6e4904d" />


```sql
CREATE TABLE Departments (
    DepartmentID INTEGER,
    DepartmentName TEXT 
);
```

**Output:**
<img width="1237" height="422" alt="image" src="https://github.com/user-attachments/assets/aad5d315-62ab-4e63-bab9-2075250d2eb2" />


**Question 8**
---
<img width="1032" height="497" alt="image" src="https://github.com/user-attachments/assets/8b1d83a5-d120-4ef5-8ddb-12e22122c366" />


```sql
INSERT INTO Student_details (RollNo,Name,Gender ,     Subject  ,   MARKS)
SELECT RollNo, Name, Gender,Subject, MARKS
FROM Archived_students;
```

**Output:**

<img width="1237" height="357" alt="image" src="https://github.com/user-attachments/assets/083ee49d-6b1e-467d-b23d-a3e616aabaf7" />


**Question 9**
---
<img width="1220" height="362" alt="image" src="https://github.com/user-attachments/assets/87f0ab84-595e-4deb-9b7e-9f8c6a0d8152" />


```sql
CREATE TABLE ProjectAssignments (
    AssignmentID INTEGER PRIMARY KEY,
    EmployeeID INTEGER,
    ProjectID INTEGER,
    AssignmentDate DATE NOT NULL,
    FOREIGN KEY (EmployeeID) REFERENCES Employees(EmployeeID),
    FOREIGN KEY (ProjectID) REFERENCES Projects(ProjectID)
);
```

**Output:**
<img width="1221" height="301" alt="image" src="https://github.com/user-attachments/assets/25f20aa5-0101-4c5d-a756-cf7d3ec602a0" />


**Question 10**
---
<img width="847" height="361" alt="image" src="https://github.com/user-attachments/assets/9c609b44-5d79-4e11-b3b1-2d52fb28bcbc" />


```sql
CREATE TABLE Products (
    ProductID INTEGER PRIMARY KEY,
    ProductName TEXT NOT NULL,
    Price REAL CHECK (Price > 0),
    Stock INTEGER CHECK ( Stock >=0)
);
```

**Output:**

<img width="1232" height="362" alt="image" src="https://github.com/user-attachments/assets/59a804ad-6136-47d6-bbe5-931bdfe99fc6" />


## GRADE
<img width="1347" height="132" alt="image" src="https://github.com/user-attachments/assets/c4385313-bea9-4f6d-9c4f-b29a86034f87" />


## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
