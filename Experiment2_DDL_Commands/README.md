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

Insert the below data into the Books table, allowing the Publisher and Year columns to take their default values.

ISBN             Title                 Author
---------------  --------------------  ---------------
978-6655443321   Big Data Analytics    Karen Adams

Note: The Publisher and Year columns will use their default values.

```sql

INSERT INTO Books (ISBN, Title, Author)
VALUES ('978-6655443321','Big Data Analytics','Karen Adams');

```

**Output:**

<img width="953" height="258" alt="image" src="https://github.com/user-attachments/assets/d19ba3c6-f08e-44c3-a672-25a40e28d63b" />



**Question 2**

---

Create a table named Shipments with the following constraints:
ShipmentID as INTEGER should be the primary key.
ShipmentDate as DATE.
SupplierID as INTEGER should be a foreign key referencing Suppliers(SupplierID).
OrderID as INTEGER should be a foreign key referencing Orders(OrderID).

```sql

CREATE TABLE Shipments(
ShipmentID INTEGER Primary key,
ShipmentDate DATE,
SupplierID INTEGER,
OrderID INTEGER,
FOREIGN KEY (SupplierID) REFERENCES  Suppliers(SupplierID)
FOREIGN KEY (OrderID) REFERENCES Orders(OrderID));

```

**Output:**

<img width="1256" height="197" alt="image" src="https://github.com/user-attachments/assets/cf3428ad-e9e0-455a-861d-51aa981e10a4" />



**Question 3**
INSERT INTO Customers(CustomerID,Name,Address,City,ZipCode)
VALUES (302,'Laura Croft','456 Elm St', 'Seattle', 98101),
(303,'Bruce Wayne','789 Oak St','Gotham',10001);
---

```sql

INSERT INTO Customers(CustomerID,Name,Address,City,ZipCode)
VALUES (302,'Laura Croft','456 Elm St', 'Seattle', 98101),
(303,'Bruce Wayne','789 Oak St','Gotham',10001);

```

**Output:**

<img width="1077" height="292" alt="image" src="https://github.com/user-attachments/assets/e203849d-ea76-4aa9-bff3-c3aaabbc510f" />



**Question 4**
---

Create a new table named contacts with the following specifications:
contact_id as INTEGER and primary key.
first_name as TEXT and not NULL.
last_name as TEXT and not NULL.
email as TEXT.
phone as TEXT and not NULL with a check constraint to ensure the length of phone is at least 10 characters

```sql

CREATE TABLE contacts (
contact_id INTEGER primary key,
first_name TEXT NOT NULL,
last_name TEXT NOT NULL,
email TEXT,
phone TEXT NOT NULL CHECK (LENGTH(phone)>=10)
);

```

**Output:**

<img width="1351" height="205" alt="image" src="https://github.com/user-attachments/assets/695fb723-0ba4-4f34-b757-7c6eaca2c5d2" />



**Question 5**

---

Insert all employees from Former_employees into Employee

Table attributes are EmployeeID, Name, Department, Salary

```sql

INSERT INTO Employee(EmployeeID, Name, Department, Salary)
SELECT EmployeeID, Name, Department, Salary
FROM Former_employees;

```

**Output:**

<img width="947" height="276" alt="image" src="https://github.com/user-attachments/assets/ab4cf089-ebd1-43f0-a7e7-f98c8839e49c" />



**Question 6**

---
create a table named jobs including columns job_id, job_title, min_salary and max_salary, and make sure that, the default value for job_title is blank and min_salary is 8000 and max_salary is NULL will be entered automatically at the time of insertion if no value assigned for the specified columns.

```sql

CREATE TABLE jobs (
job_id INTEGER PRIMARY KEY,
job_title TEXT DEFAULT ' ',
min_salary INTEGER DEFAULT 8000,
max_salary INTEGER DEFAULT NULL
);

```

**Output:**

<img width="1076" height="197" alt="image" src="https://github.com/user-attachments/assets/964d172f-1205-441c-bf42-dff78877e717" />



**Question 7**

---

Write a SQL query to Add a new column Mobilenumber as number in the Student_details table.

```sql

ALTER TABLE Student_details 
ADD Mobilenumber number;

```

**Output:**

<img width="1536" height="357" alt="image" src="https://github.com/user-attachments/assets/b77ff4e2-10ce-440f-823c-6888aa40c74e" />



**Question 8**

---
Create a table named Customers with the following columns:

CustomerID as INTEGER
Name as TEXT
Email as TEXT
JoinDate as DATETIME

```sql

CREATE TABLE Customers(
CustomerID INTEGER,
Name TEXT,
Email TEXT,
JoinDate DATETIME
);

```

**Output:**

<img width="1087" height="227" alt="image" src="https://github.com/user-attachments/assets/1c6725ef-1a9d-4824-8316-0e02b4a27a5b" />



**Question 9**

---

Write a SQL Query  to Rename attribute "name" to "first_name"  and add mobilenumber as number ,DOB as Date,State as varchar(30) in the table Companies. 

```sql

ALTER TABLE Companies
RENAME COLUMN name to first_name;
ALTER TABLE Companies
ADD COLUMN mobilenumber number;
ALTER TABLE Companies
ADD COLUMN DOB Date;
ALTER TABLE Companies
ADD COLUMN State varchar(30);

```

**Output:**

<img width="907" height="242" alt="image" src="https://github.com/user-attachments/assets/08c56161-0cea-4109-8ce6-5a923af9d7b9" />



**Question 10**

---

Create a table named Employees with the following constraints:

EmployeeID should be the primary key.
FirstName and LastName should be NOT NULL.
Email should be unique.
Salary should be greater than 0.
DepartmentID should be a foreign key referencing the Departments table.

```sql

CREATE TABLE Employees(
EmployeeID INTEGER primary key,
FirstName TEXT NOT NULL,
LastName TEXT NOT NULL,
Email TEXT UNIQUE,
Salary REAL CHECK (Salary>0),
DepartmentID INTEGER,
FOREIGN KEY (DepartmentID) REFERENCES Departments(DepartmentID)
);

```

**Output:**

<img width="1312" height="323" alt="image" src="https://github.com/user-attachments/assets/2233890b-7ea8-4927-a31e-ab8550822bfe" />



## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
