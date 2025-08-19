create database emp_data;
use ds_july_2025;
SELECT * FROM emp_data;
----#Creating the employee table#---- 
CREATE TABLE employee (
    emp_id INT PRIMARY KEY,
    first_name VARCHAR(20),
    last_name VARCHAR(20),
    salary INT,
    joining_date DATE,
    department VARCHAR(20),
    gender VARCHAR(20),
    job_title VARCHAR(20)
)
#Displaying all records 
select * from emp_data;
----#Select only top 1 record from employee table #----- 
SELECT * FROM emp_data
 ORDER BY emp_id ASC LIMIT 1;
----#Select only bottom 1 record from employee table#----
select * from emp_data
ORDER BY emp_id DESC LIMIT 1;
----#How to select a random record from a table#----
select * from emp_data
ORDER BY rand() LIMIT 1;
---#Write a query to get
    #First_name” in upper case as "first_name_upper"
	#‘first_name’ in lower case as ‘first_name_lower”
	#Create a new column “full_name” by combining “first_name” & “last_name” with space as a separator.
	#Add 'Hello ' to first_name and display result.----#
SELECT  UPPER(First_Name) AS first_name_upper,
LOWER(First_Name) AS first_name_lower,  
CONCAT(First_Name, ' ', Last_Name) AS full_name,  
CONCAT('Hello ', First_Name) AS greeting
FROM emp_data;
----#Select the employee details of#---
#Whose “first_name” is ‘Malli’
SELECT * FROM emp_data
WHERE first_name = 'Malli';
#Whose “first_name” present in ("Malli","Meena", "Anjali")
SELECT * FROM emp_data
WHERE first_name IN ('Malli', 'Meena', 'Anjali');
#Whose “first_name” not present in ("Malli","Meena", "Anjali")
SELECT * FROM emp_data
WHERE first_name NOT IN ('Malli', 'Meena', 'Anjali');
#Whose “first_name” starts with “v”
SELECT * FROM emp_data
WHERE first_name LIKE 'v%';
#Whose “first_name” ends with “i”
SELECT * FROM emp_data
WHERE first_name LIKE '%i';
#Whose “first_name” contains “o”
SELECT * FROM emp_data
WHERE first_name LIKE '%o%';
# Whose "first_name" start with any single character between 'm-v'
select * from emp_data
where first_name between 'M' and 'V';
# Whose "first_name" not start with any single character between 'm-v'
select * from emp_data
where first_name not between 'M' and 'V';
---#Write a query to get all unique values of"department" from the employee table#---
SELECT DISTINCT department
FROM emp_data;
---#Query to check the total records present in a table.---#
SELECT COUNT(*) AS total_records
FROM emp_data;
-----#Write down the query to print first letter of a Name in Upper Case and all other letter in Lower Case.(EmployDetail table)#--------
 SELECT CONCAT(UCASE(LEFT(first_name,1)), LCASE(SUBSTRING(first_name,2))) AS proper_name
FROM emp_data;
-----#Write down the query to display all employee name in one cell separated by ','. ex:-"Vikas, nikita, Ashish, Nikhil , anish"(EmployDetail table).
SELECT GROUP_CONCAT(first_name ORDER BY first_name SEPARATOR ', ') AS all_names
FROM emp_data;
-----#Query to get the below values of "salary" from employee table#-------
 # Lowest salary
 # Highest salary
 # Average salary
 # Highest salary - Lowest salary as diff_salary % of difference between Highest salary and lowest salary. (sample output format: 10.5%)
SELECT 
    MIN(salary) AS lowest_salary,
    MAX(salary) AS highest_salary,
    AVG(salary) AS average_salary,
    (MAX(salary) - MIN(salary)) AS diff_salary,
    CONCAT(ROUND(((MAX(salary) - MIN(salary)) / MIN(salary)) * 100,2),'%') AS percent_difference
FROM emp_data;
----#Select “first_name” from the employee table after removing white spaces from Right side spaces,Left side spaces Both right & left side spaces #-----
SELECT LTRIM(first_name), RTRIM(first_name), TRIM(first_name) FROM emp_data;
----#Query to check no.of records present in a table where employees having 50k salary.#----
SELECT COUNT(*) AS total_records
FROM emp_data
WHERE salary = 50000;
----#Find the most recently hired employee in each department.#-----
SELECT * FROM emp_data
WHERE joining_date = (
    SELECT MAX(joining_date)
    FROM emp_data
    );
#Case When Then End Statement Queries#
---# Display first_name and gender as M/F.(if male then M, if Female then F)#----
SELECT first_name,IF(gender='Male','M','F') AS gender_short
FROM emp_data;
---#Display first_name, salary, and a salary category. (If salary is below 50,000, categorize as 'Low'; between 50,000 and 60,000 as 'Medium'; above 60,000 as 'High')#----
SELECT first_name, salary, IF(salary<50000,'Low', IF(salary<=60000,'Medium','High')) as salary_category
FROM emp_data;
---# Display first_name, department, and a department classification. (If department is'IT', display 'Technical'; if 'HR', display 'Human Resources'; if 'Finance', display 'Accounting'; otherwise, display 'Other')#---
SELECT first_name, department,
       IF(department='IT','Technical',
          IF(department='HR','Human Resources',
             IF(department='Finance','Accounting','Other'))) AS dept_class
FROM emp_data;
---#Display first_name, salary, and eligibility for a salary raise. (If salary is less than 50,000, mark as 'Eligible for Raise'; otherwise, 'Not Eligible')#--
SELECT first_name, salary,
       IF(salary<50000,'Eligible for Raise','Not Eligible') AS raise_flag
FROM emp_data;
---#Display first_name, joining_date, and employment status. (If joining date is before '2022-01-01', mark as 'Experienced'; otherwise, 'New Hire')#---
SELECT first_name, joining_date,
       IF(joining_date<'2022-01-01','Experienced','New Hire') AS emp_status
FROM emp_data;
---#Display first_name, salary, and bonus amount. (If salary is above 60,000, add10% bonus; if between 50,000 and 60,000, add 7%; otherwise, 5%)#---
select first_name, salary, IF(salary>60000, salary* 0.10, IF(salary>=50000, salary*0.07, salary*0.05)) AS bonus_amount
FROM emp_data;
---#Display first_name, salary, and seniority level (If salary is greater than 60,000, classify as 'Senior'; between 50,000 and 60,000 as 'Mid-Level'; below 50,000 as 'Junior'#--
select first_name, salary, IF(salary>60000,'Senior', IF(salary>=50000,'Mid-Level','Junior')) AS senioritylevel
FROM emp_data;
---#Display first_name, department, and job level for IT employees. (If department is 'IT' and salary is greater than 55,000, mark as 'Senior IT Employee'; otherwise, 'Other').#---
SELECT 
    first_name,
    department,
    salary,
    IF(department = 'IT' AND salary > 55000,
        'SENIOR IT EMPLOYEE',
        'OTHER') AS Job_level
FROM
    Emp_data;
---#Display first_name, joining_date, and recent joiner status. (If an employee joined after '2024-01-01', label as 'Recent Joiner'; otherwise, 'Long-Term Employee')#---
SELECT 
    first_name,
    joining_date,
    IF(joining_date > 2024 - 01 - 01,
        ' Recent Joiner',
        'Long term Employee') AS recentjoinerstatus
FROM emp_data;
----#Display first_name, joining_date, and leave entitlement. (If joined before '2021-01-01', assign '10 Days Leave'; between '2021-01-01' and '2023-01-01', assign '20 Days Leave'; otherwise, '25 Days Leave')#----
SELECT 
    first_name,
    joining_date,
    IF(joining_date < 2021 - 01 - 01,
        '10 Days leave',
        IF(joining_date BETWEEN 2021 - 01 - 01 AND 2023 - 01 - 01,
            '20 Days leave',
            '25 days leave')) AS leave_entitlement
FROM emp_data;
---#Display first_name, salary, department, and promotion eligibility. (If salary is above 60,000 and department is 'IT', mark as 'Promotion Eligible'; otherwise, 'Not Eligible')#---
SELECT 
    first_name,
    salary,
    department,
    IF(salary > 60000 AND department = 'IT',
        'Promotion Eligible',
        'Not Eligible') AS Promotion_Eligibility
FROM
    emp_data;
---#Display first_name, salary, and overtime pay eligibility. (If salary is below 50,000, mark as 'Eligible for Overtime Pay'; otherwise, 'Not Eligible')#---
select first_name, salary,IF(salary< 50000, 'Eligible for overtime pay', 'Not Eligible') as Overtime_pay_eligibility from emp_data;
---#Display first_name, department, salary, and job title. (If department is 'HR' and salary is above 60,000, mark as 'HR Executive'; if department is 'Finance' and salary is above 55,000, mark as 'Finance Manager'; otherwise, 'Regular Employee')#---
SELECT 
    first_name,
    department,
    salary,
    job_title,
    IF(department = 'HR' AND salary > 60000,
        'HR Executive',
        IF(salary > 55000
                AND department = 'Finance',
            'Finance Manager',
            'Regular Employee')) AS job_title
FROM
    emp_data;
---#Display first_name, salary, and salary comparison to the company average. (If salary is above the company’s average salary, mark as 'Above Average'; otherwise, 'Below Average')#---
SELECT 
    first_name,
    salary,
    IF(salary > (SELECT 
                AVG(salary)
            FROM
                emp_data),
        'Above Average',
        'Below Average') AS salary_comparision
FROM
    emp_data;
---#GROUP BY #-----
---#Writing the query to get the department and department wise total(sum) salary, and displaying it in ascending and descending order according to salary.#---
SELECT department, 
SUM(salary) AS total_salary
FROM emp_data
GROUP BY department
ORDER BY total_salary ASC;

SELECT department, 
SUM(salary) AS total_salary
FROM emp_data
GROUP BY department
ORDER BY total_salary DESC;
select * from project_data;
----#Writing query to fetch Project name assign to more than one Employee#----
SELECT project_name,
       COUNT(DISTINCT emp_id_no) AS employee_count
FROM project_data
GROUP BY project_name
HAVING COUNT(DISTINCT emp_id_no) > 1;
----#Writing the query to get the department, total no. of departments, total(sum) salary with respect to department from "employee table" table.#---
SELECT 
    department,
    COUNT(*) AS total_departments,
    SUM(salary) AS total_salary
FROM
    emp_data
GROUP BY department;
---#Displaying the department-wise salary details from the "employee table": What is the average salary? (Order by salary ascending),  What is the maximum salary? (Order by salary ascending)#---
SELECT department, AVG(salary) AS average_salary
FROM emp_data
GROUP BY department
ORDER BY average_salary ASC;
SELECT department, AVG(salary) AS average_salary
FROM emp_data
GROUP BY department
ORDER BY average_salary DESC; # saalry in descending order
---#Display department-wise employee count and categorize based on size. (If a department has more than 5 employees, label it as 'Large'; between 3 and 5 as 'Medium'; otherwise,'Small')#---
SELECT COUNT(*) AS emp_count,department,
    IF(COUNT(*) > 5,'Large',
        IF(COUNT(*) BETWEEN 3 AND 5,'Medium','Small'))
FROM emp_data
GROUP BY department;
---#Display department-wise average salary and classify pay levels. (If the average salary in adepartment is above 60,000, label it as 'High Pay'; between 50,000 and 60,000  as 'Medium Pay'; otherwise, 'Low Pay').
SELECT department,AVG(salary) AS averge_salary,
    IF(AVG(salary) > 60000,'High pay',
        IF(AVG(salary) BETWEEN 50000 AND 60000,
            'medium pay',
            'Low pay')) AS pay_level FROM emp_data
GROUP BY department;
----#Display department, gender, and count of employees in each category. (Group by department and gender, showing total employees in each combination)#--
SELECT department, gender, COUNT(*) AS emp_count
FROM emp_data
GROUP BY department , gender;
----#Display the number of employees who joined each year and categorize hiring trends. (If a year had more than 5 hires, mark as 'High Hiring'; 3 to 5 as 'Moderate Hiring'; otherwise, 'Low Hiring')#--
SELECT YEAR(joining_date) AS joined_year,COUNT(*) AS hires,
    IF(COUNT(*) > 5,
        'High hires',
        IF(COUNT(*) >= 3,
            'Moderate Hiring',
            'Low Hiring')) as Hiring_trends
FROM emp_data
GROUP BY YEAR(joining_date) order by joined_year; 
---#Display department-wise highest salary and classify senior roles. (If the highest salary in a department is above 70,000, label as 'Senior Leadership'; otherwise, 'Mid-Level')#--
select department, max(salary) as Highest_salary, 
IF(max(salary)>70000, 'Senior leadership', 'Mid-Level') as senior_roles 
from emp_data
group by department;
---#Display department-wise count of employees earning more than 60,000. (Group employees by department and count those earning above 60,000, labeling departments with more than 2 such employees as 'High-Paying Team')#--
SELECT department,COUNT(*) AS count_over_60k,
IF(COUNT(*) > 2, 'High-Paying Team', 'Regular') AS pay_label
FROM emp_data
WHERE salary > 60000
GROUP BY department;
---#Query to extract the mentioned things from joining_date column. (Year, Month, Day, Current Date)#---
SELECT 
    first_name,
    joining_date,
    YEAR(joining_date) AS join_year,
    MONTH(joining_date) AS join_month,
    DAY(joining_date) AS join_day,
    CURDATE()
FROM emp_data;
---#Create two new columns that calculate the difference between joining_date and the current date. One column should show the difference in months, and the other should show the difference in days)#---
SELECT first_name, joining_date,
       TIMESTAMPDIFF(MONTH, joining_date, CURDATE()) AS months_diff,
       DATEDIFF(CURDATE(), joining_date) AS days_diff
FROM emp_data;
---# Get all employee details from the employee table whose joining year is 2020#---
select * from emp_data
 where YEAR(joining_date)  = 2020;
---#Get all employee details from the employee table whose joining month is Feb#---
select * from emp_data 
where MONTH(joining_date) = 2;
---#Get all employee details from employee table whose joining date between "2021-01-01" and "2021-12-01"#---
select * from emp_data
where joining_date between '2021-01-01' and '2021-12-01';
----#JOINS RELATED QUERIES#---
---#Get the employee name and project name from the "employee table" and "ProjectDetail" for employees who have been assigned a project, sorted by first name#---
SELECT e.first_name,
       e.last_name,
       p.project_name
FROM emp_data e
JOIN project_data p
     ON e.emp_id = p.emp_id_no
ORDER BY e.first_name;
----#Get the employee name and project name from the "employee table" and"ProjectDetail" for all employees, including those who have not been assigned a project, sorted by first name.#----
SELECT e.first_name, e.last_name, p.project_name
FROM emp_data e
LEFT JOIN project_data p ON p.emp_id_no = e.emp_id
ORDER BY e.first_name;
----#Get the employee name and project name from the "employee table" and "ProjectDetail" for all employees. If an employee has no assigned project, display "-No Project Assigned," sorted by first name.#---
SELECT e.first_name,
       IF(p.project_name IS NULL,'-No Project Assigned',p.project_name) AS project_name
FROM emp_data e
LEFT JOIN Project_data p ON p.emp_id_no = e.emp_id
ORDER BY e.first_name;
----#Get all project names from the "ProjectDetail" table, even if they are not linked to any employee, sorted by first name from the "employee table" and "ProjectDetail" table#---
SELECT p.project_name, e.first_name, e.last_name
FROM project_data p
LEFT JOIN emp_data e ON e.emp_id = p.emp_id_no
ORDER BY e.first_name, p.project_name;
----#Find the project names from the "ProjectDetail" table that have not been assigned to any employee using the "employee table" and "ProjectDetail" table.#----
SELECT project_name
FROM project_data p
LEFT JOIN emp_data e ON e.emp_id = p.emp_id_no
WHERE e.emp_id IS NULL;
---#Get the employee name and project name for employees who are assigned to more than one project#----
SELECT e.first_name, e.last_name, p.project_name
FROM emp_data e
JOIN project_data  p ON p.emp_id_no = e.emp_id
WHERE e.emp_id IN (
  SELECT emp_id_no
  FROM project_data
  GROUP BY emp_id_no
  HAVING COUNT(DISTINCT project_id) > 1
)
ORDER BY e.first_name, p.project_name;
---#Get records from the "ProjectDetail" table where the corresponding employee ID does not exist in the "employee table."#----
SELECT p.*
FROM project_data p
LEFT JOIN emp_data e ON p.emp_id_no = e.emp_id
WHERE e.emp_id IS NULL;
---#Get all project names from the "ProjectDetail" table, even if they are not linked to any employee, sorted by first name from the "employee table" and "ProjectDetail" table.#---
SELECT p.project_name, e.first_name, e.last_name
FROM project_data p
LEFT JOIN emp_data e ON e.emp_id = p.emp_id_no
ORDER BY e.first_name, p.project_name;
---#Find the project names from the "ProjectDetail" table that have not been assigned to any employee using the "employee table" and "ProjectDetail" table.#---
SELECT
  p.project_name,
  e.first_name,
  e.last_name,
  ROW_NUMBER() OVER (PARTITION BY p.project_name ORDER BY e.first_name) AS emp_order
FROM project_data p
LEFT JOIN emp_data e
  ON e.emp_id = p.emp_id_no
ORDER BY e.first_name, p.project_name;
---#Find the project names from the "ProjectDetail" table that have not been assigned to any employee using the "employee table" and "ProjectDetail" table.#--
SELECT project_name
FROM (
  SELECT
    p.project_name,
    COUNT(e.emp_id) OVER (PARTITION BY p.project_name) AS emp_count_per_project
  FROM project_data p
  LEFT JOIN emp_data e
    ON e.emp_id = p.emp_id_no
) AS project_summary
WHERE emp_count_per_project = 0
GROUP BY project_name
ORDER BY project_name;
---#Get the employee name and project name for employees who are assigned to more than one project.#----
SELECT e.first_name, e.last_name, p.project_name, pc.projects_per_employee
FROM emp_data e
JOIN project_data  p  ON p.emp_id_no = e.emp_id
JOIN (
  SELECT emp_id_no AS emp_id, COUNT(DISTINCT project_id) AS projects_per_employee
  FROM project_data
  GROUP BY emp_id_no
) pc ON pc.emp_id = e.emp_id
WHERE pc.projects_per_employee > 1
ORDER BY e.first_name, p.project_name;
---#Get the project name and the employee names of employees working on projects that have more than one employee assigned.#---
SELECT
  p.project_name,
  GROUP_CONCAT(CONCAT(e.first_name, ' ', e.last_name)
               ORDER BY e.first_name SEPARATOR ', ') AS employees,
  COUNT(DISTINCT e.emp_id) AS employee_count
FROM project_data p
JOIN emp_data e
  ON e.emp_id = p.emp_id_no
GROUP BY p.project_name
HAVING COUNT(DISTINCT e.emp_id) > 1
ORDER BY p.project_name;
---#Get records from the "ProjectDetail" table where the corresponding employee ID does not exist in the "employee table."#---
SELECT p.*
FROM project_data p
LEFT JOIN emp_data e
  ON e.emp_id = p.emp_id_no
WHERE e.emp_id IS NULL
ORDER BY p.project_name;
---#Assign a row number to each employee within their department based on salary in descending order#---
SELECT
  emp_id, first_name, last_name, department, salary,
  ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) AS rn
FROM emp_data;
---#Rank employees within each department based on salary using RANK()#----
SELECT emp_id, first_name, last_name, department, salary,
  RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS rnk
FROM emp_data;
---#Rank employees within each department based on salary using DENSE_RANK().#---
SELECT
  emp_id, first_name, last_name, department, salary,
  DENSE_RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS drnk
FROM emp_data;
---#Find the highest-paid employee in each department using RANK().#---
SELECT *
FROM (
  SELECT e.*,
         RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS rnk
  FROM emp_data e
) t
WHERE rnk = 1;
---#Find the second highest-paid employee in each department using RANK()#--------
SELECT *
FROM (
  SELECT e.*,
         RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS rnk
  FROM emp_data e
) t
WHERE rnk = 2;
----#Rank employees based on their years of experience within each department.#-----
SELECT
  emp_id, first_name, last_name, department,
  TIMESTAMPDIFF(YEAR, joining_date, CURDATE()) AS years_exp,
  RANK() OVER (
    PARTITION BY department
    ORDER BY TIMESTAMPDIFF(YEAR, joining_date, CURDATE()) DESC
  ) AS exp_rank
FROM emp_data;
----#Find the employee with the earliest join date in each department using RANK().#------
SELECT *
FROM (
  SELECT e.*,
         RANK() OVER (PARTITION BY department ORDER BY joining_date ASC) AS rnk
  FROM emp_data e
) t
WHERE rnk = 1;
---#Find the employees who earn more than the average salary of their department#----
SELECT
  emp_id,
  first_name,
  last_name,
  department,
  salary,
  dept_avg_salary,
  RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS dept_rank
FROM (
  SELECT
    e.*,
    AVG(salary) OVER (PARTITION BY department) AS dept_avg_salary
  FROM emp_data e
) t
WHERE salary > dept_avg_salary
ORDER BY department, dept_rank;
---#Rank employees within each job title in every department based on salary.#---- 
SELECT
  emp_id, first_name, last_name, department, job_title, salary,
  RANK() OVER (PARTITION BY department, job_title ORDER BY salary DESC) AS rnk
FROM emp_data
ORDER BY department, job_title, rnk;
---#Find the top 3 highest-paid employees in each department.#--- 
SELECT *
FROM (
  SELECT
    emp_id, first_name, last_name, department, salary,
    ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) AS rn
  FROM emp_data
) t
WHERE rn <= 3
ORDER BY department, rn, salary DESC;
---#Find employees who belong to the top 10% earners within their department using PERCENT_RANK().#----
SELECT emp_id, first_name, last_name, department, salary, pct_rank
FROM (
  SELECT
    emp_id, first_name, last_name, department, salary,
    PERCENT_RANK() OVER (PARTITION BY department ORDER BY salary) AS pct_rank
  FROM emp_data
) x
WHERE pct_rank >= 0.9
ORDER BY department, salary DESC;
---#Assign row numbers to employees based on their joining year using PARTITION BY YEAR(join_date)#----
SELECT
  emp_id, first_name, last_name,
  YEAR(joining_date) AS join_year,
  ROW_NUMBER() OVER (PARTITION BY YEAR(joining_date) ORDER BY emp_id) AS rn_in_year
FROM emp_data
ORDER BY join_year, rn_in_year;
----#Rank employees based on the number of projects handled within each department.#----- 
WITH per_emp AS (
  SELECT e.emp_id, e.first_name, e.last_name, e.department,
         COUNT(p.project_id) AS project_count
  FROM emp_data e
  LEFT JOIN project_data p ON p.emp_id_no = e.emp_id
  GROUP BY e.emp_id, e.first_name, e.last_name, e.department
)
SELECT *,
       RANK() OVER (PARTITION BY department ORDER BY project_count DESC) AS dept_proj_rank
FROM per_emp
ORDER BY department, dept_proj_rank, project_count DESC;
------#Find employees who are the only ones in their department (departments with only one employee)#----
SELECT *
FROM (
  SELECT e.*,
         COUNT(*) OVER (PARTITION BY department) AS dept_size
  FROM emp_data e
) t
WHERE dept_size = 1;
----#Find the highest-paid employee in each job role within a department.#-----
SELECT emp_id, first_name, last_name, department, job_title, salary
FROM (
  SELECT e.*,
         RANK() OVER (PARTITION BY department, job_title ORDER BY salary DESC) AS rnk
  FROM emp_data e
) t
WHERE rnk = 1
ORDER BY department, job_title, salary DESC;
----#Find employees who have been working in the company the longest in each department.#---- 
SELECT emp_id, first_name, last_name, department, joining_date
FROM (
  SELECT e.*,
         RANK() OVER (PARTITION BY department ORDER BY joining_date ASC) AS rnk
  FROM emp_data e
) t
WHERE rnk = 1
ORDER BY department;# MY-SQL_ASS-1
