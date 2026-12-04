# Lab 8 - Films with Actors - join table
<img src="../img/num/eight.webp" width="100">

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

:two: Display the number of films per actor 
| acteur_prenom | acteur_nom |  nb_films | 
|--- |--- |--- |
|  Leonardo | DICAPRIO | 1|
| Brad | PITT | 2 |

:three: Add a film: TITANIC   
:four: Find the film that has no actor

| film | 
|--- |
|  TITANIC |

:five: Link Leonardo DICAPRIO to the film TITANIC  

:six: Display all films with their actors 
 | film | acteur_prenom | acteur_nom |
|--- |--- |--- |
|Once Upon the time |  Leonardo | DICAPRIO |
|Once Upon the time |  Brad | PITT |
|Fight Club |  Brad | PITT |
|TITANIC |  Leonardo | DICAPRIO |

:seven: Add an actor: TOM CRUISE

:eight: Display the number of films per actor, including TOM CRUISE
| acteur_prenom | acteur_nom |  nb_films | 
|--- |--- |--- |
|  Leonardo | DICAPRIO | 2 |
| Brad | PITT | 2 |
| TOM | CRUISE | 0 |

**9** - Display the actors who played in 2 films with <code>HAVING</code>
| acteur_prenom | acteur_nom |  nb_films | 
|--- |--- |--- |
|  Leonardo | DICAPRIO | 2|
| Brad | PITT | 2 |



**10** - On average, how many actors play in 1 film?
| acteur_par_film |
|--- |
| 1.3333 |


**11** - Delete the 3 tables with <code>DROP TABLE</code> 
