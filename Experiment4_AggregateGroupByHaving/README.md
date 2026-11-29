# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
How many appointments are scheduled for each patient?

Sample table: Appointments Table

name                  type
--------------------  ----------
AppointmentID         INTEGER
PatientID             INTEGER
DoctorID              INTEGER
AppointmentDateTime   DATETIME
Purpose               TEXT
Status                TEXT

```sql
select 
PatientID,
count(AppointmentID) as TotalAppointments
from 
Appointments 
group by
PatientID;-- Paste your SQL code below for Question 1
```

**Output:**

<img width="935" height="675" alt="image" src="https://github.com/user-attachments/assets/dff1cc49-6097-462f-8364-e7b495165389" />


**Question 2**
---
How many prescriptions were written in each frequency category (e.g., once daily, twice daily)?

Sample tablePrescriptions Table

<img width="955" height="137" alt="image" src="https://github.com/user-attachments/assets/ce101563-f503-4e32-9ad9-798c70fd1aac" />

For example:

Result
Frequency      TotalPrescriptions
-------------  ------------------
Every 3 weeks  1
Every 6 hours  1
Once           1
Once daily     4
Once daily at  1
Pending        1
Twice daily    1

```sql
select Frequency, count(*) as TotalPrescriptions
from Prescriptions
group by Frequency 
order by Frequency;
```

**Output:**

<img width="836" height="612" alt="image" src="https://github.com/user-attachments/assets/409070da-fe54-4e04-b247-a9141b3f87bb" />


**Question 3**
---
What is the average dosage prescribed for each medication?

Sample tablePrescriptions Table

<img width="955" height="136" alt="image" src="https://github.com/user-attachments/assets/b85947ec-d2a7-403e-8a77-42f43b55e3b0" />

For example:

Result
Medication     AvgDosage
-------------  ----------
Ciprofloxacin  500.0
Doxorubicin    60.0
Ibuprofen      400.0
Levothyroxine  50.0
Lisinopril     10.0
MMR            0.5
Pending        0.0
Prenatal vita  1.0
Sertraline     50.0
Topiramate     25.0


```sql
select
Medication,
avg(cast(Dosage as float)) as AvgDosage
from 
Prescriptions
group by
Medication;
```

**Output:**

<img width="745" height="810" alt="image" src="https://github.com/user-attachments/assets/1b1fb2fb-a2e5-4040-8cd1-631e74195709" />


**Question 4**
---
Write a SQL query to determine the number of customers who received at least one grade for their activity.

Sample table: customer

customer_id |   cust_name    |    city    | grade | salesman_id 

-------------+----------------+------------+-------+-------------

        3002 | Nick Rimando   | New York   |   100 |        5001

        3007 | Brad Davis     | New York   |   200 |        5001

        3005 | Graham Zusi    | California |   200 |        5002

 

For example:

Result
COUNT
----------
8

```sql
select COUNT(GRADE) AS COUNT
from customer;
```

**Output:**

<img width="540" height="382" alt="image" src="https://github.com/user-attachments/assets/93018de1-085b-4a4e-95f5-4dbce0bf240e" />


**Question 5**
---
Write a SQL query to return the total number of rows in the 'customer' table where the city is Noida.

Sample table: customer

<img width="846" height="191" alt="image" src="https://github.com/user-attachments/assets/99e570cc-8751-4d78-a346-cd5bcc900ec3" />

For example:

Result
COUNT
----------
1


```sql
select count(*) as COUNT
from customer 
where city = 'Noida';
```

**Output:**

<img width="467" height="382" alt="image" src="https://github.com/user-attachments/assets/d5119113-19f6-42d2-aae3-bb7ab7105147" />


**Question 6**

Write a SQL query to return the total number of rows in the 'customer' table where the city is not Noida.

Sample table: customer

<img width="838" height="173" alt="image" src="https://github.com/user-attachments/assets/c371df15-2676-4fed-80f7-e4910bfff7fb" />

For example:

Result
COUNT
----------
9


```sql
select count(*) as COUNT
from customer
where city != 'Noida';
```

**Output:**

<img width="435" height="370" alt="image" src="https://github.com/user-attachments/assets/ba7f9535-8429-4f28-b6e2-c2fb23ea4fd7" />


**Question 7**
---
Write a SQL query to Calculate the average email length (in characters) for people who lives in Mumbai city

Table: customer

name        type
----------  ----------
id          INTEGER
name        TEXT   
city        TEXT
email       TEXT
phone       INTEGER
For example:

Result
avg_email_length_below_30
-------------------------
14.0

```sql
select avg(length(email)) as avg_email_length_below_30
from customer
where city = 'Mumbai';
```

**Output:**

<img width="648" height="367" alt="image" src="https://github.com/user-attachments/assets/0bae27fd-a4e6-43cb-8aba-132a8a89842a" />


**Question 8**
---
Write the SQL query that accomplishes the selection of number of products for each category from products table which includes only those products where the category ID is greater than 2.

Sample table: products

<img width="790" height="172" alt="image" src="https://github.com/user-attachments/assets/f1c2e6dc-dd13-4a8f-a5e4-8fc1ee107c69" />

For example:

Result
category_id  COUNT
-----------  ----------
3            3

```sql
select category_id, count(*) as COUNT
from products 
where category_id>2
group by category_id;
```

**Output:**

<img width="601" height="395" alt="image" src="https://github.com/user-attachments/assets/aaf01343-8b77-434c-bcab-41cf4bb70c61" />


**Question 9**
---
Write the SQL query that achieves the selection of product names and the maximum price for each category from the "products" table, and includes only those products where the maximum price is greater than 15.

Sample table: products

<img width="785" height="172" alt="image" src="https://github.com/user-attachments/assets/e1b0b843-9328-4044-9a59-056c04c7ade0" />

For example:

Result
category_id  product_name  Price
-----------  ------------  ----------
1            Orange        15.5
2            Monitor       25

```sql
select category_id, product_name, max(price) as Price
from products
group by category_id
having max(price)>15;
```

**Output:**

<img width="827" height="437" alt="image" src="https://github.com/user-attachments/assets/2c0f929e-8dbb-4c5d-ab90-6dcb9e5189ed" />


**Question 10**
---
Write the SQL query that accomplishes the grouping of data by age, calculates the maximum income for each age group, and includes only those age groups where the maximum income is greater than 2,000,000.

Sample table: employee

<img width="780" height="180" alt="image" src="https://github.com/user-attachments/assets/e94a8be6-de52-4edf-8db0-b3b30fba72a2" />

For example:

Result
age         MAX(income)
----------  -----------
35          5000000


```sql
select age, MAX(income)
from employee
group by age 
having MAX(income)>2000000;
```

**Output:**

<img width="640" height="428" alt="image" src="https://github.com/user-attachments/assets/002fc313-d2d5-4079-b4d1-70ebeae8afa1" />



## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
