# Lab 08 - Films with Actors - join table
## :warning: The solution

<img src="../img/c.webp" width="100">  <img src="../img/num/eight.webp" width="100">


<img src="../img/tp/td7/titanic.webp" width="80">

## The relational model
<img src="../img/db-svg/09-film_has_acteur.png" width="600">

## The data
<img src="../img/xl/05-jointure.png" width="600">

## As a reminder, here is the table structure with the data
```sql
DROP DATABASE IF EXISTS prime_vdo;
CREATE DATABASE prime_vdo CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE prime_vdo;

CREATE TABLE film (
  id INT  NOT NULL AUTO_INCREMENT,
  nom VARCHAR(100) NOT NULL,
  CONSTRAINT pk_film PRIMARY KEY(id)
)ENGINE=INNODB;

CREATE TABLE acteur (
  id INT NOT NULL AUTO_INCREMENT,
  prenom VARCHAR(100) NOT NULL,
  nom VARCHAR(100) NOT NULL,
   CONSTRAINT pk_acteur PRIMARY KEY(id)
)ENGINE=INNODB;

CREATE TABLE film_has_acteur (
  film_id INT NOT NULL,
  acteur_id INT NOT NULL,
  CONSTRAINT pk_film_has_acteur PRIMARY KEY (film_id, acteur_id)
)ENGINE=INNODB;

ALTER TABLE film_has_acteur ADD CONSTRAINT fk_acteur FOREIGN KEY (acteur_id) REFERENCES acteur (id);
ALTER TABLE film_has_acteur ADD CONSTRAINT fk_film FOREIGN KEY (film_id) REFERENCES film (id);

##############
## The data
##############

INSERT INTO acteur (id, prenom, nom) VALUES
(1, 'Brad', 'PITT'),
(2, 'Léonardo', 'Dicaprio');

INSERT INTO film (id, nom) VALUES
(1, 'Fight Club'),
(2, 'Once Upon a time in Hollywood');

INSERT INTO film_has_acteur 
(film_id, acteur_id) 
VALUES 
('1', '1'), 
('2', '1'), 
('2', '2');
```


:one: Display all of Brad PITT's films 

| film | acteur_prenom | acteur_nom |
|--- |--- |--- |
|Once Upon the time |  Brad | PITT |
|Fight Club |  Brad | PITT |

```sql
USE prime_vdo;

SELECT 
film.nom AS film,
acteur.prenom,
acteur.nom
FROM film
INNER JOIN film_has_acteur  ON film.id = film_has_acteur.film_id
INNER JOIN acteur ON acteur.id = film_has_acteur.acteur_id
WHERE acteur_id=1
```
:two: Display the number of films per actor
| acteur_prenom | acteur_nom |  nb_films | 
|--- |--- |--- |
|  Leonardo | DICAPRIO | 1|
| Brad | PITT | 2 |

```sql
USE prime_vdo;

SELECT 
f.nom AS film,
count(fha.acteur_id) AS nb_acteurs
FROM  film f
INNER JOIN film_has_acteur fha ON f.id = fha.film_id
GROUP BY (f.id)
```

:three: Add a film: TITANIC
```sql
USE prime_vdo;
INSERT INTO film (nom) VALUES ('TITANIC');
```
:four: Find the film that has no actor
| film | 
|--- |
|  TITANIC |


```sql
USE prime_vdo;

SELECT 
film.nom, 
acteur_id
FROM film
LEFT JOIN film_has_acteur on film.id=film_has_acteur.film_id
WHERE acteur_id IS NULL
```
:five: Link Leonardo DICAPRIO to the film TITANIC

```sql
USE prime_vdo;
INSERT INTO film_has_acteur (film_id,acteur_id) VALUES (3,2);
```
:six: Display all films with their actors 
 | film | acteur_prenom | acteur_nom |
|--- |--- |--- |
|Once Upon the time |  Leonardo | DICAPRIO |
|Once Upon the time |  Brad | PITT |
|Fight Club |  Brad | PITT |
|TITANIC |  Leonardo | DICAPRIO |
```sql
USE prime_vdo;

SELECT 
film.nom AS film,
acteur.prenom,
acteur.nom
FROM film
INNER JOIN film_has_acteur  ON film.id = film_has_acteur.film_id
INNER JOIN acteur ON acteur.id = film_has_acteur.acteur_id
```

:seven: Add an actor: TOM CRUISE  
```sql
USE prime_vdo;
INSERT INTO acteur (prenom,nom) VALUES ('TOM','CRUISE');
```

:eight: Display the number of films per actor, including TOM CRUISE

| acteur_prenom | acteur_nom |  nb_films | 
|--- |--- |--- |
| Brad | PITT | 2 |
|  Leonardo | DICAPRIO | 1|
| TOM | CRUISE | 0 |

```sql
USE prime_vdo;
SELECT 
acteur.prenom,
acteur.nom,
COUNT(film.id) AS nb_films
FROM acteur
LEFT JOIN film_has_acteur  ON acteur.id = film_has_acteur.acteur_id
LEFT JOIN film ON film.id = film_has_acteur.film_id
GROUP BY (acteur.id);
```


**Another option**

```sql
USE prime_vdo;
SELECT 
acteur.prenom,
acteur.nom,
COUNT(film.id) AS nb_films
FROM film
INNER JOIN film_has_acteur  ON film.id = film_has_acteur.film_id
RIGHT JOIN acteur ON acteur.id = film_has_acteur.acteur_id
GROUP BY (acteur.id);
```

**9** - Display the actors who played in 2 films with <code>HAVING</code>
| acteur_prenom | acteur_nom |  nb_films | 
|--- |--- |--- |
|  Leonardo | DICAPRIO | 2|
| Brad | PITT | 2 |
```sql
USE prime_vdo;
SELECT 
acteur.prenom,
acteur.nom,
COUNT(film.id) AS nb_films
FROM acteur
INNER JOIN film_has_acteur  ON acteur.id = film_has_acteur.acteur_id
INNER JOIN film ON film.id = film_has_acteur.film_id
GROUP BY (acteur.id)
HAVING nb_films >= 2;
```

**10** - On average, how many actors play in 1 film?
| acteur_par_film |
|--- |
| 1,3333 |
```sql
USE prime_vdo;

SELECT AVG(info.nb_films) AS acteurs_par_film
FROM (
SELECT 
acteur.prenom,
acteur.nom,
COUNT(film.id) AS nb_films
FROM acteur
LEFT JOIN film_has_acteur  ON acteur.id = film_has_acteur.acteur_id
LEFT JOIN film ON film.id = film_has_acteur.film_id
GROUP BY (acteur.id)) AS info;
```
**Another option, creating a temporary table**
```sql
USE prime_vdo;
-- CREATE TEMPORARY TABLE IF NOT EXISTS table2 AS (SELECT * FROM table1)
CREATE TEMPORARY TABLE IF NOT EXISTS temp AS
(
  SELECT 
  acteur.prenom,
  acteur.nom,
  COUNT(film.id) AS nb_films
  FROM acteur 
  LEFT JOIN film_has_acteur  ON acteur.id = film_has_acteur.acteur_id
  LEFT JOIN film ON film.id = film_has_acteur.film_id
  GROUP BY (acteur.id) 
);

SELECT AVG(nb_films) AS acteurs_par_film
FROM temp;
DROP TABLE temp;
```

**11** - Delete the 3 tables with <code>DROP TABLE</code>  
```sql
DROP TABLE film_has_acteur;
DROP TABLE film;
DROP TABLE acteur;
```  
OR 

```sql
USE prime_vdo;

ALTER TABLE film_has_acteur DROP FOREIGN KEY fk_acteur;
ALTER TABLE film_has_acteur DROP FOREIGN KEY fk_film;
DROP table acteur;
DROP table film;
DROP table film_has_acteur;
```
OR 
```sql
DROP DATABASE prime_vdo;
```
