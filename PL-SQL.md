## Reference

+ [PL/SQL Tutorial - Tutorialspoint](http://www.tutorialspoint.com/plsql/)


```plsql
SET serveroutput ON;
DECLARE 
    -- constant declaration 
    message CONSTANT VARCHAR2(20) := 'Hello, World!'; 
    -- other declarations 
    cntr  INTEGER := 0; 
    lcalc INTEGER := 0; 
    name1 INTEGER; 
    -- array declaration
    TYPE namesarray IS varray(5) OF VARCHAR2(10); 
    TYPE grades IS varray(5) OF INTEGER;
    -- array defintion
    names NAMESARRAY; 
    marks GRADES; 
BEGIN 
    dbms_output.Put_line(message); 
    dbms_output.Put_line('---------------------------'); 
    -- array initialization
    names := Namesarray('Kavita', 'Pritam', 'Ayan', 'Rishav', 'Aziz'); 
    marks := Grades(98, 97, 78, 87, 92);
    -- array looping
    FOR name1 IN 1..names.count LOOP 
        dbms_output.Put_line(Names(name1)); 
    END LOOP; 
    dbms_output.Put_line('---------------------------'); 

    -- normal for loop
    FOR cntr IN 1..5 LOOP
        -- conditional statement
        IF ( cntr = 5 ) THEN 
          lcalc := cntr * 2; 
          dbms_output.Put_line('If lcalc: ' || lcalc); 
        ELSE 
          lcalc := cntr * 0; 
          dbms_output.Put_line('else lcalc: ' || lcalc); 
        END IF; 
    END LOOP; 
    dbms_output.Put_line('lcalc: ' || lcalc); 
END; 

/ 

```