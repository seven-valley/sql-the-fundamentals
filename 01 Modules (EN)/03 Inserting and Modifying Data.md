# Module 03 - Inserting and Modifying Data 


<a href="../00 PDF Files - Course Materials (EN)/03 Inserting and Modifying Data.pdf">
  <img src="../img/mod/m3.webp" width="300">
</a>  
<br>
<a href="../00 PDF Files - Course Materials (EN)/03 Inserting and Modifying Data.pdf">
The PDF: 03 Inserting Data
</a> 
<br><br>
  
------------------------------------------
CRUD:
- **C** as in **C**REATE
- **R** as in **R**EAD
- **U** as in **U**PDATE
- **D** as in **D**ELETE
  
We are going to use:  
- **CREATE** with <code>INSERT</code>  
- **UPDATE** with <code>UPDATE</code>  
- **DELETE** with <code>DELETE</code> & <code>TRUNCATE</code>  
------------------------------------------

<img src="../img/tp/td2/star.webp" width="80"> <img src="../img/tp/td2/matrix.webp" width="80"> <img src="../img/tp/td2/pulp.webp" width="80">

  
| id | titre | sortie |
|---|---|---|
| 1 | STAR WARS | 1977/05/25 |
| 2 | THE MATRIX | 1999/06/23 |
| 3 | PULP FICTION | 1994/10/26 |

------------------------------------------
  
To insert data into a table, here is the structure:
```sql
INSERT INTO film (...) VALUES (...);
```

:one: I specify the fields:
```sql
INSERT INTO film (id,titre,sortie) VALUES (...);
```
:two: Then I enter the values:
```sql
INSERT INTO film (id,titre,sortie) VALUES (1,'STAR WARS','1977/05/25');
```

I don't have to provide the ID because we added <code>AUTO_INCREMENT</code> when creating the table 
```sql
INSERT INTO film (titre,sortie) VALUES ('STAR WARS','1977/05/25');
```

Several rows can be chained like this:

```sql
INSERT INTO film (...) VALUES
(...),
(...),
(...);
```
**Which gives**:
```sql
INSERT INTO film (id,titre,sortie) VALUES
(1,'STAR WARS','1977/05/25'),
(2,'THE MATRIX','1999/06/23'),
(3,'PULP FICTION','1994/10/26');
```
**Or without the IDs**:
```sql
INSERT INTO film (titre,sortie) VALUES
('STAR WARS','1977/05/25'),
('THE MATRIX','1999/06/23'),
('PULP FICTION','1994/10/26');
```
## Deleting one or more records

:warning: **Remember to empty the table** :scream:  
  

To empty the **whole** table (all records):  

Use <code>DELETE</code> to delete a film  
Delete a film  
Delete one record
```sql
DELETE FROM film WHERE id=1;
```

  
To empty the table with <code>TRUNCATE</code> and restart at ID=1:
```sql
TRUNCATE film;
```

## Modifying a record
I can modify 1 field:  
```sql
UPDATE  film SET 
titre='STAR WARS 2'
WHERE id = 1;
```
I can modify several fields:  
```sql
UPDATE  film SET 
titre='STAR WARS 2',
annee = '1988'
 WHERE id = 1;
```
Remember to put a comma <code>,</code> to separate each line
