create keyspace bigdata with replication={'class':'SimpleStrategy', 'replication_factor':1};
use bigdata;
create table employee(employee_id int PRIMARY KEY, department text, lastname text, years_with_company int, empno int, emp_name text, jobtitle text, hiredate text, salary int, anualsalary int, deptno int, managerid int);
copy bigdata.employee(employee_id, department, lastname, years_with_company, empno, emp_name, jobtitle, hiredate, salary, anualsalary, deptno, managerid) from '/opt/dse/bindu/vbindu.csv' WITH DELIMITER='|' AND HEADER=TRUE;
desc bigdata.employee

select empno, emp_name, jobtitle, hiredate from employee;
select emp_name, salary from employee where jobtitle='clerk' allow filtering; 
select emp_name, salary from employee where hiredate='december 17,1980' allow filtering;
select emp_name,anualsalary from employee;
select department, deptno from employee where deptno>=20 allow filtering;
select emp_name, salary, managerid from employee where salary=500 allow filtering;