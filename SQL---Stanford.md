### subqueries in SQL
---------------

#### Lecture 06-04

#### Subquery in where clause

+ Reference : https://www.youtube.com/watch?v=IJPXosPGLTU&index=13&list=PL6hGtHedy2Z4EkgY76QOcueU8lAC4o6c3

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
+ It will not return distinct record, so will have to add 'distinct' keyword

+ Duplicate may impact the result set when we use aggregate function like avg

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
+ maximum enrollment without max function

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
+ It does not work as expected, because it is checking for some ('any') not 'all'

```sql
SELECT sname,
       gpa
FROM student
WHERE gpa >= ALL
    (SELECT gpa
     FROM student)
```
+ any/all operator can be written exist or not exist operator. Tricky operator, so analyse query before using it.

















