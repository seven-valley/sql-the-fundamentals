# Lab 5 - The World of Cats with a foreign key
## :warning: The solution

<img src="../img/c.webp" width="100"> <img src="../img/num/five.webp" width="100">  

<img src="../img/db-svg/05-chat-couleur.png" width="400">

<img src="../img/xl/02-tp-chat.png" width="600">

![maincoon](../img/tp/tp1/maincoon.webp)
![siamois](../img/tp/tp1/siamois.webp)
![bengal](../img/tp/tp1/bengal.webp)
![scottish](../img/tp/tp1/scottish.webp)



# Goals:
:one: Create the database **spa**  
:two: Create the table **chat** (cat)  
:three: Create the table **couleur** (colour)  
```sql
# 1 Create the spa database
DROP DATABASE IF EXISTS spa;
-- CREATE THE DATABASE
CREATE DATABASE spa CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE spa;

# 2 Create the chat table  
CREATE TABLE chat (
 id int NOT NULL AUTO_INCREMENT,
 nom VARCHAR(50) NOT NULL,
 age INT NOT NULL,
 couleur_id int NULL, # the field can be null
 CONSTRAINT pk_chat PRIMARY KEY (id)
)ENGINE=INNODB;

# 3 Create the couleur table 
CREATE TABLE couleur (
 id int NOT NULL AUTO_INCREMENT,
 nom VARCHAR(50) NOT NULL,
 CONSTRAINT pk_couleur PRIMARY KEY (id)
)ENGINE=INNODB;

ALTER TABLE chat ADD CONSTRAINT fk_couleur FOREIGN KEY (couleur_id) REFERENCES couleur(id);
```

:four: Insert the data  
```sql
USE spa;

# 1 we start with the couleur table
INSERT INTO couleur (nom) VALUES
('marron'),
('bleu'),
('vert');

# 1 then the chat table
INSERT INTO chat (nom,age,couleur_id) VALUES
('maine coon',20,1),
('siamois',15,2),
('bengal',18,1),
('scottish fold',10,1),
('domestique',21,null);
```

# I test and display
```sql
USE spa;

SELECT  nom FROM chat; 
```
| nom | 
|---|
| maine coon |
| siamois |
| bengal | 
| scottish fold |
| domestique |

-----------------------------------------------

```sql
USE spa;

SELECT  nom FROM couleur; 
```
| nom | 
|---|
| marron |
| bleu |
| vert | 
-----------------------------------------------

:five: Display the cats with their eye colours using <code>INNER JOIN</code>
| id | nom | yeux | age |
|---|---|---|---|
| 1 | Maine coon | marron | 20 |
| 2 | Siamois | bleu | 15 |
| 3 | Bengal | marron | 18 |
| 4 | Scottish Fold | marron | 10 | 
```sql
USE spa;
# id	nom	yeux	age
SELECT
chat.id AS id,
chat.nom AS nom,
couleur.nom AS yeux,
chat.age AS age
FROM chat
INNER JOIN couleur
ON chat.couleur_id = couleur.id
```
:six: Display the cats with their eye colours, including the domestic cat, using <code>LEFT JOIN</code>
| id | nom | yeux | age |
|---|---|---|---|
| 1 | Maine coon | marron | 20 |
| 2 | Siamois | bleu | 15 |
| 3 | Bengal | marron | 18 |
| 4 | Scottish Fold | marron | 10 | 
| 5 | Domestique | PAS DE COULEURS | 21 | 
```sql
USE spa;
# id	nom	yeux	age
SELECT
chat.id AS id,
chat.nom AS nom,
 COALESCE(couleur.nom,'PAS DE COULEUR') AS yeux,
chat.age AS age
FROM chat
LEFT JOIN couleur
ON chat.couleur_id = couleur.id
```

:seven: Display the cat that has no eye colour
| id | nom | age |
|---|---|---|
| 5 | Domestique | 21 | 
```sql
USE spa;

SELECT
chat.id AS id,
chat.nom AS nom,
chat.age AS age
FROM chat
WHERE couleur_id IS NULL;
```
:eight: Display the number of cats per eye colour
| couleur | nb_chat |
|---|---|
| marron | 3 |
| bleu | 1 |
```sql
USE spa;

SELECT
couleur.nom AS couleur,
COUNT(chat.id) AS nb_chat
FROM couleur
INNER JOIN chat 
ON couleur.id = chat.couleur_id
GROUP BY(couleur.id)
```
**another option**
```sql
USE spa;

SELECT
couleur.nom AS couleur,
COUNT(chat.id) AS nb_chat
FROM chat
INNER JOIN couleur
ON chat.couleur_id = couleur.id
GROUP BY (couleur.id);
```


:nine: Display the number of cats per eye colour, including the colour "vert" (green)
| couleur | nb_chat |
|---|---|
| marron | 3 |
| bleu | 1 |
| vert | 0 |
```sql
SELECT
couleur.nom AS couleur,
COUNT(chat.id) AS nb_chat
FROM couleur
LEFT JOIN chat 
ON couleur.id = chat.couleur_id
GROUP BY(couleur.id)
```
**another option**
```sql
USE spa;

SELECT
couleur.nom AS couleur,
COUNT(chat.id) AS nb_chat
FROM chat
RIGHT JOIN couleur
ON chat.couleur_id = couleur.id
GROUP BY (couleur.id);
```

**10** Display the average number of eye colours assigned per cat :cactus::cactus::cactus::cactus:  
| moyenne_couleur_yeux |
|---|
| 1.3333 |

```sql
USE spa;

SELECT avg(info.nb_chat) as moyenne_couleur_yeux 
FROM(
SELECT
	couleur.nom AS couleur,
	COUNT(chat.id) AS nb_chat
	FROM couleur
	LEFT JOIN chat 
	ON couleur.id = chat.couleur_id
	GROUP BY(couleur.id)) as info ;
  ```
# Bonus: pseudo-code for dbdiagram

<img src="../img/dbdiagram.svg" width="200">  

[dbdiagram](https://dbdiagram.io/home) 
**dbdiagram prompt:**
```
Table couleur{
  id int [pk,not null, increment]
  nom varchar(30) [not null]
}
Table chat{
  id int [pk,not null, increment]
  nom varchar(30) [not null]
  couleur_id int [null]
}
Ref: "couleur"."id" < "chat"."couleur_id"
```