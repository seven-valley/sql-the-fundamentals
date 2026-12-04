# :cocktail: Lab 4 VIP Cocktail - part 2
<img src="../img/num/four.webp" width="100"> 
Getting started with the commands:  
  
<code>INSERT INTO</code>    
<code>SELECT</code>    
   
| id | prenom | nom | age | inscription | etat | statut | cv | salaire |
|---|---|---|---|---|---|---|---|---|
| 1 | Brad | PITT | 60 | 01/01/1970 | 1 | non membre | lorem ipsum | 2 000 000 |
| 2 | George | CLONEY | 62 | 01/01/1999 | 1 | membre  | juste beau | 4 000 000 |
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
:one: - Add the data        
:two: - Display the highest salary (with MAX)  [w3 max doc](https://www.w3schools.com/sql/func_mysql_max.asp)    
:three: - Display the lowest salary (with MIN)  [w3 min doc](https://www.w3schools.com/sql/func_mysql_min.asp)      
:four: - Display the name of the actor (and their salary) with the lowest salary with <code>LIMIT</code> & <code>ORDER BY</code>  
:five: - Display the name of the actor (and their salary) with the highest salary with <code>LIMIT</code> & <code>ORDER BY</code>   
:six: - Display the average salary  
:seven: - Display the number of people  
:eight: - Display the actors with a salary between 1,000,000 and 4,000,000 with <code>BETWEEN</code>  
:nine: - Write a query using <code>UPPER()</code> & <code>LOWER()</code>    
**10** - Display the people whose first name contains 'bra'  
**11** - Sort the members by age  
**12** - Display the number of "membre" (member) actors   
**13** - Display the number of members and non-members  

# Expected results

:two: - Display the highest salary (with MAX)  [w3 max doc](https://www.w3schools.com/sql/func_mysql_max.asp)    
  
| plus_gros_salaire |
|---|
| 4000000 |
  
:three: - Display the lowest salary (with MIN)  [w3 min doc](https://www.w3schools.com/sql/func_mysql_min.asp) 
   
| plus_petit_salaire |
|---|
| 1000000 |
  
:four: - Display the name of the actor (and their salary) with the lowest salary with <code>LIMIT</code> & <code>ORDER BY</code>
    
| prenom | nom | salaire |
|---|---|---|
| Jean | DUJARDIN | 1000000 |
  
:five: - Display the name of the actor (and their salary) with the highest salary with <code>LIMIT</code> & <code>ORDER BY</code>
  
| prenom | nom | salaire |
|---|---|---|
| George | CLONEY | 4000000 |
     
:six: - Display the average salary
  
| salaire_moyen |
|---|
| 2333333.3333 |   
  
:seven: - Display the number of people  
  
| nb_personnes |
|---|
| 3 | 
  
:eight: - Display the actors with a salary between 1,000,000 and 4,000,000 with <code>BETWEEN</code>
  
| id | prenom | nom | salaire |
|---|---|---|---|
| 1 | Brad | PITT | 2 000 000 |
  
:nine: - Write a query using <code>UPPER()</code> & <code>LOWER()</code> 
  
| id | prenom | nom |
|---|---|---|
| 1 | Brad | pitt | 


| id | prenom | nom |
|---|---|---|
| 1 | BRAD | pitt | 


**10** - Display the people whose first name contains 'bra'  
  
| id | prenom | nom | salaire |
|---|---|---|---|
| 1 | Brad | PITT | 2 000 000 |
   
**11** - Sort the members by age 
   
| prenom | nom | age |
|---|---|---|
| Jean | DUJARDIN | 51 |
| George | Cloney | 62 |
  
**12** - Display the number of "membre" (member) actors 
  
| nb_membres |
|---|
| 2 | 
  
**13** - Display the number of members and of "non membre" (non-member) actors
   
| membre | nb_acteur| 
|---|---|
| membre | 2 |  
| non membre | 1 | 
