# Lab 6 - Films with Categories
## :warning: The solution

<img src="../img/c.webp" width="100"> <img src="../img/num/six.webp" width="100">

<img src="../img/db-svg/06-film_categ.png" width="600">
  


| id | titre | sortie | categorie |
|---|---|---|---|
| 1 | STAR WARS | 1977/05/25 | Sciences Fiction |
| 2 | THE MATRIX | 1999/06/23 | Sciences Fiction |
| 3 | PULP FICTION | 1994/10/26 | Thriller |

# Goals:
:one: Create the database **netflix**  
:two: Create the table **film**  
:three: Create the table **categ**  
:four: Insert the data  
```sql

# 1 Create the database
DROP DATABASE IF EXISTS netflix;
CREATE DATABASE netflix CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE netflix;

# 2 film table
CREATE TABLE film (
    id INT NOT NULL AUTO_INCREMENT,
    titre VARCHAR(255) NOT NULL,
    sortie DATE NOT NULL,
    categ_id INT NULL,
    CONSTRAINT pk_film PRIMARY KEY(id)
) ENGINE=InnoDB; 

# 3 categ table
CREATE TABLE categ (
 id int NOT NULL AUTO_INCREMENT,
 nom VARCHAR(50) NOT NULL,
 CONSTRAINT pk_categ PRIMARY KEY (id)
)ENGINE=INNODB;

ALTER TABLE film ADD CONSTRAINT fk_categ FOREIGN KEY (categ_id) REFERENCES categ(id);
```

:four: Insert the data
```sql
USE netflix;
INSERT INTO categ (nom) VALUES
('Science fiction'),
('Thriller');

INSERT INTO film (titre,sortie,categ_id) VALUES
('STAR WARS','1977/05/25',1),
('THE MATRIX','1999/06/23',1),
('PULP FICTION','1994/10/26',2);
```  

:five: Display all the Science Fiction films
| id | titre | sortie | categorie |
|---|---|---|---|
| 1 | STAR WARS | 1977/05/25 | Science Fiction |
| 2 | THE MATRIX | 1999/06/23 | Science Fiction |
```sql
USE netflix;
SELECT 
film.id AS id,
titre,
sortie,
categ.nom AS categorie
FROM film
INNER JOIN categ on film.categ_id=categ.id 
WHERE categ.id = 1
```
:six: Display the number of Science Fiction films
| categorie | nb_film |
|---|---|
| Science Fiction | 2 |
```sql
USE netflix;
SELECT
categ.nom AS categorie, 
COUNT(film.id) AS nb_film
FROM film
INNER JOIN categ on film.categ_id=categ.id 
WHERE categ.id = 1
```


:seven: Display the number of films per category

| categorie | nb_film |
|---|---|
| Science Fiction | 2 |
| Thriller | 1 |
```sql
USE netflix;
SELECT
categ.nom AS categorie, 
COUNT(film.id) AS nb_film
FROM film
INNER JOIN categ on film.categ_id=categ.id 
GROUP BY categ.id
```