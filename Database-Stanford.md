## DB Course

+ [CS145 Introduction to Databases](http://web.stanford.edu/class/cs145/)

+ [Database Stanford Dbclass](https://www.youtube.com/playlist?list=PL6hGtHedy2Z4EkgY76QOcueU8lAC4o6c3)

+ [18 Essential SQL Interview Questions (Toptal)](http://www.toptal.com/sql/interview-questions)

## Hierarchical Query

```sql
CREATE TABLE corporate_slaves(
  slave_id INTEGER PRIMARY KEY,
  supervisor_id REFERENCES corporate_slaves,
  name varchar(100)
);
```
```sql
insert into corporate_slaves values (1, NULL, 'Big Boss Man');
insert into corporate_slaves values (2, 1, 'VP Marketing');
insert into corporate_slaves values (3, 1, 'VP Sales');
insert into corporate_slaves values (4, 3, 'Joe Sales Guy');
insert into corporate_slaves values (5, 4, 'Bill Sales Assistant');
insert into corporate_slaves values (6, 1, 'VP Engineering');
insert into corporate_slaves values (7, 6, 'Jane Nerd');
insert into corporate_slaves values (8, 6, 'Bob Nerd');
```
```sql
SELECT *
FROM
  (SELECT t1.supervisor_id supervisor_id,
    t1.slave_id slave_id,
    t2.supervisor_id supervisor_id1,
    t2.slave_id slave_id1
  FROM
    (SELECT DISTINCT t1.supervisor_id,
      t1.slave_id
    FROM corporate_slaves t1,
      corporate_slaves t2
    WHERE t1.supervisor_id= t2.supervisor_id
    AND t1.supervisor_id  = 1
    ) t1,
    corporate_slaves t2
  WHERE t1.slave_id=t2.supervisor_id(+)
  ) t11 ,
  corporate_slaves t22
WHERE t11.slave_id1=t22.supervisor_id (+);
```

``` sql
drop table test_connect_by;

create table test_connect_by (
  parent_1     number,
  child_1      number
);

insert into test_connect_by values (1,2);
insert into test_connect_by values ( 2,3);
insert into test_connect_by values ( 3,4);
insert into test_connect_by values ( 2,5);


SELECT  level,parent_1,connect_by_root parent_1,child_1 from test_connect_by 
 CONNECT BY PRIOR  child_1= parent_1 ;
```

##### Reference

+ http://www.cs.duke.edu/courses/fall04/cps116/lectures/11-recursion.pdf

+ http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.367.6352&rep=rep1&type=pdf

+ http://philip.greenspun.com/sql/


## [Lecture-06-04: Subquery in where clause ](https://www.youtube.com/watch?v=IJPXosPGLTU&index=13&list=PL6hGtHedy2Z4EkgY76QOcueU8lAC4o6c3)

```sql
SELECT sid,
       sname
FROM student
WHERE sid IN
    (SELECT sid
     FROM Apply
     WHERE major='CS');
```
+ Same query can be written using join condition :-

```sql
SELECT student.sid,
       sname
FROM student,
     apply
WHERE student.sid = apply.sid
  AND major = 'CS'
```
+ It will not return distinct record, so will have to add `distinct` operator

+ Duplicate may impact the result set when we use aggregate function like `avg`

#### corelate subquery in where clause

```sql
SELECT cName,
       STATE
FROM Colleage cq
WHERE EXISTS
    (SELECT *
     FROM college c2
     WHERE c2.STATE = c1.STATE
       AND c1.cname <> c2.cname)
```
+ maximum enrollment without using `max` function

```sql
SELECT sNmae
FROM college c1
WHERE NOT EXISTS
    (SELECT *
     FROM college c2
     WHERE c2.enrollmnet > c1.enrollmnet);
```
+ using join

```sql
SELECT sq.sNmae,
       s1.gpa
FROM student s1,
     student s2
WHERE s1.gpa > s2.gpa;
```
+ It does not work as expected, because it is checking for some (`any` operator) not `all` operator

```sql
SELECT sname,
       gpa
FROM student
WHERE gpa >= ALL
    (SELECT gpa
     FROM student)
```
+ `any/all` operator can be written `exist` or `not exist` operator. Tricky operator, so analyse query before using it.


```sql
with test1 as (select * from app_user where id<3),
test2 as (select * from app_user where id > 1)
select * from test1 union all select * from test2;
```

## Oracle PL/SQL

+ http://infolab.stanford.edu/~ullman/fcdb/oracle/or-plsql.html

+ https://web.stanford.edu/dept/itss/docs/oracle/10gR2/appdev.102/b14261/sqloperations.htm

+ http://plsql-tutorial.com/index.htm

+ [Oracle 11G PLSQL Part 3 PLSQL Variables](https://www.youtube.com/watch?v=Bx5fIyZFv-g)

+ [Oracle 11G PLSQL Part 4 Working with Procedures](https://www.youtube.com/watch?v=HrbFUGZgfTE)

+ [Oracle 11G PLSQL Part 5 Working with Functions](https://www.youtube.com/watch?v=-oSqJV8QNDE)

+ [Common Mistakes in Oracle PL/SQL Programming](https://www.youtube.com/watch?v=ecNP8KBX_sc)

+ [Oracle PL/SQL - Oresoft LWC](https://www.youtube.com/playlist?list=PL3245012E0631F7AE)

+ [PL/SQL - TutorialsPont](http://www.tutorialspoint.com/plsql/plsql_arrays.htm)

#### Bitmap Index
----
+ [Why do we need Bit Map Index](https://www.youtube.com/watch?v=Qb7cmGBSHXo)
+ [Bitmap_index - wiki](https://en.wikipedia.org/wiki/Bitmap_index)
+ [Bitmap Index vs. B-tree Index: Which and When?](http://www.oracle.com/technetwork/articles/sharma-indexes-093638.html)
+ [Oracle Bitmap Index Techniques](http://www.dba-oracle.com/oracle_tips_bitmapped_indexes.htm)
+ [Multi-column BITMAP index vs. multiple BITMAP indices?](https://community.oracle.com/thread/2382512)


#### Oracle
----
+ [Oracle - Analytic Function](Oracle---Analytic-Function)

#### Query Processor
----
#### Build a query parsing tree

#### Operator:

+ Table scan operator
+ Row scan operator
+ sort operator in memory
+ sort-merge operator
+ Iterator

#### Query optimizer algorithm depending on the temporary storage

+ Pipeline (on the fly)
+ materalized

#### Database Access Algorithm

+ Sorting based method
+ hash based method
+ index based method

#### Oracle Explain Plan
----
 + [Understanding Oracle QUERY PLAN - A 10 minutes guide](http://dwbi.org/database/oracle/38-oracle-query-plan-a-10-minutes-guide)
 + [How to Read and Interpret an Explain Plan](http://www.morganslibrary.org/pres/lad10/peoug_xplan.pdf)
 + [The Oracle Optimizer Explain the Explain Plan](http://www.oracle.com/technetwork/database/bi-datawarehousing/twp-explain-the-explain-plan-052011-393674.pdf)
 + [Oracle SQL Plan Execution: How it really works](http://blog.tanelpoder.com/files/Oracle_SQL_Plan_Execution.pdf)
 + [SQL: Explain Plan for knowing the Query performance](https://www.youtube.com/watch?v=wD-RB7i-Ld8)
 + [How do I display and read the execution plans for a SQL statement](https://blogs.oracle.com/optimizer/entry/displaying_and_reading_the_execution_plans_for_a_sql_statement)
 + [How do I view the Explain Plan in Oracle Sql developer?](http://stackoverflow.com/questions/30070910/how-do-i-view-the-explain-plan-in-oracle-sql-developer)
 + [Lecture 5 Oracle Database Performance Tuning 1 - Guy Harrison](https://www.youtube.com/watch?v=Ah1xjCl6Axg)
 + [Lecture 5 Oracle Database Performance Tuning 2 - Guy Harrison](https://www.youtube.com/watch?v=f-C3nqaqND0)
 + [Oracle SQL Tuning Expert Series - Understanding Indexes](https://www.youtube.com/watch?v=Z4hKomnGHFA)
 + [Using SQLTXPLAIN to Diagnose SQL Statements Perforning Poorly Part 1](https://www.youtube.com/watch?v=c2U5TxkI2iM)
 

#### Performace Optimization in oracle:
----
+ [Oracle Cost Based Optimizer Basics](https://www.youtube.com/watch?v=CjY8TCU69TU)
+ [Oracle SQL Tuning - Oracle Execution Plans for Beginners](https://www.youtube.com/watch?v=7H7mRiBAXk0)
+ [Oracle SQL Tuning Expert Series - Understanding Indexes](https://www.youtube.com/watch?v=Z4hKomnGHFA)
+ [Query Analysis and Optimizing in Oracle](https://www.youtube.com/watch?v=t519f5AbKpc)


#### Timezone in oracle:
----
+ [Oracle default_timezone & dbtimezone tips](http://dba-oracle.com/bk_oracle_timezone.htm)
+ [Automating timestamps with a trigger](https://www.youtube.com/watch?v=Xh6__4y3i3I)
+ [oracle date and time functions](https://www.youtube.com/watch?v=H18UWBoHhHY)
+ [List of tz database time zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)
+ [List of time zones by country](https://en.wikipedia.org/wiki/List_of_time_zones_by_country)
+ [List of time zone abbreviations](https://en.wikipedia.org/wiki/List_of_time_zone_abbreviations)
+ [Daylight saving time by country](https://en.wikipedia.org/wiki/Daylight_saving_time_by_country)
+ [Daylight saving time](https://en.wikipedia.org/wiki/Daylight_saving_time)
+ [Oracle Daylight Savings Time (DST) Date Conversion Tips](http://www.dba-oracle.com/t_oracle_daylight_saving_time_dst_date_conversion.htm)
+ [Write Time Zone Aware Code in Oracle :](http://www.devx.com/dbzone/Article/30501/0/page/3)
+ [datetime function ppt](http://www-is.offis.uni-oldenburg.de/sqlkurs/sql/pdf/Les16.pdf)
+ [Oracle Datetime functions](http://www.w3resource.com/oracle/datetime-functions/)
+ [Minimalistic Oracle](http://minimalistic-oracle.blogspot.in/2014/02/working-with-time-zone-information.html)

