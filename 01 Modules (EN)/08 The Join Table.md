# Module 08 - The Join Table
<a href="../00 PDF Files - Course Materials (EN)/08 The Join Table.pdf">
  <img src="../img/mod/m8.webp" width="300">
</a>  
<br>
<a href="../00 PDF Files - Course Materials (EN)/08 The Join Table.pdf">
The PDF: 08 The Join Table
</a> 
      
<br><br>    

<img src="../img/tp/td7/once.webp" width="80"> <img src="../img/tp/td7/fight-club.webp" width="80"> 

## The relational model
<img src="../img/db-svg/09-film_has_acteur.png" width="800">

## The data
<img src="../img/xl/05-jointure.png" width="800">
  
<img src="../img/tp/td7/once2.jpg" width="200">


## The database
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
```
## The data
```sql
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

# Display all films and their actors
```sql
SELECT 
film.nom AS film,
acteur.prenom,
acteur.nom
FROM film
INNER JOIN film_has_acteur  ON film.id = film_has_acteur.film_id
INNER JOIN acteur ON acteur.id = film_has_acteur.acteur_id
```
 | film | acteur_prenom | acteur_nom |
|--- |--- |--- |
|Once Upon the time |  Leonardo | DICAPRIO |
|Once Upon the time |  Brad | PITT |
|Fight Club |  Brad | PITT |

# Bonus: pseudo-code for dbdiagram
<img src="../img/dbdiagram.svg" width="200">  

[dbdiagram](https://dbdiagram.io/home) 
**dbdiagram prompt:**
```
Table "film" {
  "id" INT [pk, not null, increment]
  "nom" VARCHAR(100) [not null]
}
Table "acteur" {
  "id" INT [pk, not null, increment]
  "prenom" VARCHAR(100) [not null]
  "nom" VARCHAR(100) [not null]
}
Table "film_has_acteur" {
  "film_id" INT [not null]
  "acteur_id" INT [not null]
  Indexes {
    (film_id, acteur_id) [pk]
  }
}
Ref "fk_acteur":"acteur"."id" < "film_has_acteur"."acteur_id"
Ref "fk_film":"film"."id" < "film_has_acteur"."film_id"
```
