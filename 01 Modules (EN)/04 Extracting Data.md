# Module 04 - Extracting Data

<a href="../00 PDF Files - Course Materials (EN)/04 Extracting Data.pdf">
  <img src="../img/mod/m4.webp" width="300">
</a>  
<br>
<a href="../00 PDF Files - Course Materials (EN)/04 Extracting Data.pdf">
The PDF: 04 Extracting Data
</a> 

## As a reminder, here is the table structure with the data 
```sql
DROP DATABASE IF EXISTS videotheque;
CREATE DATABASE videotheque CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE videotheque;
CREATE TABLE film (
    id INT NOT NULL AUTO_INCREMENT,
    titre VARCHAR(255) NOT NULL,
    sortie DATE NOT NULL,
    CONSTRAINT pk_film PRIMARY KEY(id)
) ENGINE=InnoDB; 
# the data
INSERT INTO film (titre,sortie) VALUES
('STAR WARS','1977/05/25'),
('THE MATRIX','1999/06/23'),
('PULP FICTION','1994/10/26');
``` 
  
## SELECT
The **SELECT** command extracts all the films with <code>*</code>
```sql
SELECT * FROM film
```
This command displays:  
| id | titre | sortie |
|---|---|---|
| 1 | STAR WARS | 1977/05/25 |
| 2 | THE MATRIX | 1999/06/23 |
| 3 | PULP FICTION | 1994/10/26 |
  
-----------------------------------------------------------------------------------
  
It is better to target specific fields:
Each field is separated by a comma <code>,</code>
Indeed, <code>*</code> uses too many resources  

```sql
SELECT id,titre FROM film
```
This command displays:  
| id | titre |
|---|---|
| 1 | STAR WARS |
| 2 | THE MATRIX |
| 3 | PULP FICTION |

## AS
I can also define aliases with **AS**  
It is better to put the fields on several lines for readability  
```sql
SELECT 
id AS numero,
titre AS nom
FROM film
```
This command displays:  
| numero | nom |
|---|---|
| 1 | STAR WARS |
| 2 | THE MATRIX |
| 3 | PULP FICTION |
  
## WHERE
I can also add a condition with **WHERE**
```sql
SELECT 
id,titre,sortie
FROM film
WHERE id=1
```
This command displays:  
| id | titre | sortie |
|---|---|---|
| 1 | STAR WARS | 1977/05/25 |


## AND
I can filter with **WHERE** and **AND**  
```sql
SELECT 
id,titre,sortie
FROM film
WHERE titre='STAR WARS'
AND id=1
```
This command displays:  
| id | titre | sortie |
|---|---|---|
| 1 | STAR WARS | 1977/05/25 |

## LIMIT
I can also limit the number of results with **LIMIT** 
```sql
SELECT 
id,titre,sortie
FROM film
LIMIT 2
```
This command displays:  
| id | titre | sortie |
|---|---|---|
| 1 | STAR WARS | 1977/05/25 |
| 2 | THE MATRIX | 1999/06/23 |

  
## ORDER BY
To sort the films by date I use <code>ORDER BY</code>
with <code>ASC</code> or <code>DESC</code>
```sql
SELECT 
id,titre,sortie
FROM film
ORDER BY sortie DESC
```

This command displays:  
| id | titre | sortie |
|---|---|---|
| 2 | THE MATRIX | 1999/06/23 |
| 3 | PULP FICTION | 1994/10/26 |
| 1 | STAR WARS | 1977/05/25 |

## COUNT
To count the number of films I use <code>COUNT()</code>

```sql
SELECT 
COUNT(id) AS nb_films
FROM film
```

This command displays:  
| nb_films |
|---|
| 3 | 

## LIKE
```sql
SELECT 
id,
titre,
sortie
FROM film 
WHERE titre LIKE 'st%'
```
This command displays: 
| id | titre | sortie |
|---|---|---|
| 1 | STAR WARS | 1977/05/25 |

# SUM

# AVG

# COUNT GROUP BY
