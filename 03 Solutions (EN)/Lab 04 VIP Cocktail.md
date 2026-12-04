# :cocktail: Lab 4 VIP Cocktail - part 2
## :warning: The solution
<img src="../img/c.webp" width="100"> <img src="../img/num/four.webp" width="100"> 

  
| id | prenom | nom | age | inscription | etat | statut | cv | salaire |
|---|---|---|---|---|---|---|---|---|
| 1 | Brad | PITT | 60 | 01/01/1970 | 1 | non membre | lorem ipsum | 2 000 000 |
| 2 | George | Cloney | 62 | 01/01/1999 | 1 | membre  | juste beau | 4 000 000 |
| 3 | Jean | DUJARDIN | 51 | 01/01/1994 | 0 | membre | brice de nice | 1 000 000 |
    
![brad](../img/tp/tp2/brad.webp)
![george](../img/tp/tp2/george.webp)
![jean](../img/tp/tp2/jean.webp)
## As a reminder, here is the table structure
```sql

DROP DATABASE IF EXISTS invitation;
CREATE DATABASE invitation CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE invitation;

CREATE TABLE inv_personne(
    id int NOT NULL AUTO_INCREMENT, 
    prenom VARCHAR(100) NOT NULL,
    nom VARCHAR(100) NOT NULL,
    age INT NOT NULL,
    inscription DATE NOT NULL,
    etat TINYINT NOT NULL DEFAULT 1, 
    statut ENUM('membre','non membre') NOT NULL DEFAULT 'non membre',
    cv TEXT, 
    salaire INT NOT NULL,
    CONSTRAINT pk_personne PRIMARY KEY(id) 
) ENGINE=InnoDB; 
```

# The solution:
:one: - Add the data 
```sql
-- SELECT the database
USE invitation;
-- empty the table of its data
TRUNCATE inv_personne;
-- insert the DATA
INSERT INTO inv_personne 
    (prenom,nom,age,inscription,etat,statut,cv,salaire)  
VALUES
('Brad','PITT',	60,'1970-01-01',1,'non membre','lorem ipsum', 2000000),
('George','CLONEY',62,'1999-01-01',1,'membre','juste beau',4000000),
('Jean','DUJARDIN',51,'1994-01-01',0,'membre','brice de nice',1000000);
```       

:two: - Display the highest salary (with MAX)  [w3 max doc](https://www.w3schools.com/sql/func_mysql_max.asp)    
  
| plus_gros_salaire |
|---|
| 4000000 |
```sql
USE invitation;
SELECT 
    MAX(salaire) AS plus_gros_salaire 
FROM inv_personne;
```
  
:three: - Display the lowest salary (with MIN)  [w3 min doc](https://www.w3schools.com/sql/func_mysql_min.asp) 
   
| plus_petit_salaire |
|---|
| 1000000 |
```sql
USE invitation;
SELECT 
    MIN(salaire) AS plus_petit_salaire 
FROM inv_personne;
```
  
:four: - Display the name of the actor (and their salary) with the lowest salary with <code>LIMIT</code> & <code>ORDER BY</code>
    
| prenom | nom | salaire |
|---|---|---|
| Jean | DUJARDIN | 1000000 |
  
```sql
USE invitation;
SELECT 
prenom,nom,salaire
FROM inv_personne 
ORDER BY salaire ASC
LIMIT 1;
```

:five: - Display the name of the actor (and their salary) with the highest salary with <code>LIMIT</code> & <code>ORDER BY</code>
  
| prenom | nom | salaire |
|---|---|---|
| George | CLONEY | 4000000 |
  
```sql
USE invitation;
SELECT 
prenom,nom,salaire
FROM inv_personne 
ORDER BY salaire DESC
LIMIT 1;
```     
:six: - Display the average salary
  
| salaire_moyen |
|---|
| 2333333.3333 |   

```sql
USE invitation;
SELECT 
AVG(salaire) AS salaire_moyen 
FROM inv_personne
```

:seven: - Display the number of people  
  
| nb_personnes |
|---|
| 3 | 

```sql
USE invitation;
SELECT 
COUNT(id) AS nb_personnes
FROM inv_personne
```  
:eight: - Display the actors with a salary between 1,000,000 and 4,000,000 with <code>BETWEEN</code>
  
| id | prenom | nom | salaire |
|---|---|---|---|
| 1 | Brad | PITT | 2000000 |

```sql
USE invitation;
SELECT
prenom,nom,salaire
FROM inv_personne
WHERE salaire BETWEEN 1000001 AND 3999999;
``` 
**alternative** with <code>WHERE</code> & <code>AND</code>  

```sql
USE invitation;
SELECT
    prenom,nom
FROM inv_personne
WHERE salaire > 1000000
AND salaire < 4000000;
```  
:nine: Write a query using  <code>UPPER()</code> & <code>LOWER()</code> 
  
| id | prenom | nom |
|---|---|---|
| 1 | Brad | pitt | 

```sql
USE invitation;
SELECT
    id,
    prenom,
    LOWER(nom) AS nom
FROM inv_personne
WHERE id=1;
```
--------------------------------------------------

| id | prenom | nom |
|---|---|---|
| 1 | BRAD | pitt | 
```sql
USE invitation;
SELECT
    id,
    UPPER(prenom) AS prenom,
    nom
FROM inv_personne
WHERE id=1;
```

**10** - Display the people whose first name contains 'bra'  
  
| id | prenom | nom | salaire |
|---|---|---|---|
| 1 | Brad | PITT | 2 000 000 |

```sql
SELECT nom, prenom ,salaire
FROM personne
WHERE prenom LIKE '%bra%'
```   

**11** - Sort the members by age 
   
| prenom | nom | age |
|---|---|---|
| Jean | DUJARDIN | 51 |
| George | Cloney | 62 |

 ```sql
SELECT 
prenom,nom,age
FROM inv_personne
WHERE type='membre'
ORDER BY age,nom ASC; # from youngest to oldest
``` 
**12** - Display the number of "membre" (member) actors 
  
| nb_membres |
|---|
| 2 | 

```sql
USE invitation;
SELECT
    COUNT(id) AS nb_membres
FROM inv_personne
WHERE statut ='membre'
GROUP BY statut
```


**13** - Display the number of members and of "non membre" (non-member) actors
   
| membre | nb_acteur| 
|---|---|
| non membre | 1 | 
| membre | 2 | 


```sql
USE invitation;
SELECT
    statut, COUNT(id)
FROM inv_personne
GROUP BY statut
```
