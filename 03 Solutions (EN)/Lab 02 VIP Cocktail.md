# :cocktail: Lab 2 - VIP Cocktail
## :warning: The solution
<img src="../img/c.webp" width="100">  <img src="../img/num/two.webp" width="100"> 

We are going to create a guest list for VIP parties  
![brad](../img/tp/tp2/brad.webp)
![george](../img/tp/tp2/george.webp)
![jean](../img/tp/tp2/jean.webp)
  

## Part 1 - Creating the table
Each person has:
  
- a first name
- a last name  
- an age  
- their registration date
- a state: valid or NOT valid (a boolean)
- a status: member or non-member (an enumeration)
- a CV
- an annual salary
  
| id | prenom | nom | age | inscription | etat | statut | cv | salaire |
|---|---|---|---|---|---|---|---|---|
| 1 | Brad | PITT | 60 | 01/01/1970 | 1 | non membre | lorem ipsum | 2 000 000 |
| 2 | George | CLONEY | 62 | 01/01/1999 | 1 | membre  | juste beau | 4 000 000 |
| 3 | Jean | DUJARDIN | 51 | 01/01/1994 | 0 | membre | brice de nice | 1 000 000 |


:one: Create a database: **invitation**  
:two: Create a table: **personne** (person)  
:three: Add the prefix <code>inv_</code> to your table  
   
## The relational model
<img src="../img/db-svg/03-personne.png" width="200">


## The solution  :heart_eyes: :
```sql

DROP DATABASE IF EXISTS invitation;
CREATE DATABASE invitation CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

USE invitation;
DROP TABLE IF EXISTS inv_personne;
CREATE TABLE inv_personne(
    id int NOT NULL AUTO_INCREMENT, 
    prenom VARCHAR(100) NOT NULL,
    nom VARCHAR(100) NOT NULL,
    age INT NOT NULL,
    inscription DATE NOT NULL,
    etat TINYINT NOT NULL DEFAULT 1, -- 1 ok, 0 not ok
    statut ENUM('membre','non membre') NOT NULL DEFAULT 'non membre',
    cv TEXT, -- can be null / if we don't specify NULL
    salaire INT NOT NULL,
    CONSTRAINT pk_personne PRIMARY KEY(id) # pk_personne: the name of the primary key constraint
) ENGINE=InnoDB; 
 
```
