# Module 07 - Using Multiple Joins
<a href="../00 PDF Files - Course Materials (EN)/07 Using Multiple Joins.pdf">
  <img src="../img/mod/m7.webp" width="300">
</a>  
<br>
<a href="../00 PDF Files - Course Materials (EN)/07 Using Multiple Joins.pdf">
THE PDF: 07 Using Multiple Joins
</a> 

***Extracting data from several tables linked by joins***

With several <code>INNER JOIN</code>s  
With several <code>LEFT JOIN</code>s

<img src="../img/db-svg/07-le_village.png" width="700">

<img src="../img/xl/04-village.png" width="800">

## The database & the data

```sql
DROP DATABASE IF EXISTS le_village;
CREATE DATABASE le_village CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE le_village;
######################################
# The tables
######################################

CREATE TABLE pays (
  id INT NOT NULL AUTO_INCREMENT,
  nom VARCHAR(255) NOT NULL,
  CONSTRAINT pk_pays PRIMARY KEY (id)
)ENGINE=INNODB;

CREATE TABLE region (
  id int NOT NULL AUTO_INCREMENT,
  nom VARCHAR(255) NOT NULL,
  pays_id int NOT NULL,
  CONSTRAINT pk_region PRIMARY KEY (id)
)ENGINE=INNODB;

CREATE TABLE ville (
  id int NOT NULL AUTO_INCREMENT,
  nom VARCHAR(255) NOT NULL,
  region_id int NOT NULL,
  CONSTRAINT pk_ville PRIMARY KEY (id)
)ENGINE=INNODB;


ALTER TABLE region ADD CONSTRAINT fk_pays FOREIGN KEY (pays_id) REFERENCES pays (id);
ALTER TABLE ville ADD CONSTRAINT fk_region FOREIGN KEY (region_id) REFERENCES region (id);

######################################
# The DATA
######################################

INSERT INTO pays (id, nom) VALUES
(1, 'France'),
(2, 'Belgique');

INSERT INTO region (id, nom, pays_id) VALUES
(2, 'Bretagne', 1);

INSERT INTO ville (id, nom, region_id) VALUES
(1, 'Rennes', 2),
(2, 'Brest', 2);
```


## Display the cities by country
| pays | ville |
|---|---|
| France | Rennes |
| France | Brest |


__**Build the SQL query in 7 steps!**__

-----------------------------------------------------------
:one: I start from the <code>pays</code> table 
   
<img src="../img/tp/td8/etape1.webp" width="600">

```sql
SELECT
pays.nom
FROM pays

```

-----------------------------------------------------------
:two: I target the <code>region</code> table  
  
<img src="../img/tp/td8/etape2.webp" width="600">

```sql

SELECT
pays.nom
FROM pays
INNER JOIN region

```

-----------------------------------------------------------
:three: I look at the join between the 2 tables  
I take the <code>id</code> field coming from the <code>pays</code> table 
  
<img src="../img/tp/td8/etape3.webp" width="650">

```sql

SELECT
pays.nom
FROM pays
INNER JOIN region ON pays.id

```

-----------------------------------------------------------
:four: I look at the join between the 2 tables  
I take the <code>pays_id</code> field of the <code>region</code> table 
  
<img src="../img/tp/td8/etape4.webp" width="600">

```sql

SELECT
pays.nom
FROM pays
INNER JOIN region ON pays.id = region.pays_id

```

-----------------------------------------------------------
:five: I target the <code>ville</code> table

<img src="../img/tp/td8/etape5.webp" width="600">

```sql

SELECT
pays.nom
FROM pays
INNER JOIN region ON pays.id = region.pays_id
INNER JOIN ville 

```
-----------------------------------------------------------
:six: I look at the join between the 2 tables  
I take the <code>id</code> field coming from the <code>region</code> table 

<img src="../img/tp/td8/etape6.webp" width="600">

```sql

SELECT
pays.nom
FROM pays
INNER JOIN region ON pays.id = region.pays_id
INNER JOIN ville ON region.id

```

-----------------------------------------------------------
:seven: I look at the join between the 2 tables  
I take the <code>region_id</code> field of the <code>ville</code> table 

<img src="../img/tp/td8/etape7.webp" width="600">

```sql

SELECT
pays.nom,ville.nom
FROM pays
INNER JOIN region ON pays.id = region.pays_id
INNER JOIN ville ON region.id = ville.region_id

```
-----------------------------------------------------------
-----------------------------------------------------------
And there you go!  :smiley: :heart_eyes:
```sql
USE le_village;
# display the cities by country
SELECT
pays.nom AS pays,
ville.nom AS nom
FROM pays
INNER JOIN region ON pays.id = region.pays_id
INNER JOIN ville ON region.id = ville.region_id;
```
| pays | ville |
|---|---|
| France | Rennes |
| France | Brest |

-----------------------------------------------------------
-----------------------------------------------------------


## Display the number of cities per country
_Even countries with 0 cities_

We replace the <code>INNER</code>s with <code>LEFT</code>

```sql
USE le_village;

SELECT
pays.nom AS pays,
COUNT(ville.id)  AS nb_ville
FROM pays
LEFT JOIN region ON pays.id = region.pays_id
LEFT JOIN ville ON region.id = ville.region_id;
GROUP BY (pays.id)
```
| pays | nb_ville |
|---|---|
| France | 2 | 
| Belgique | 0 | 


## Display the cities with their region and country


```sql
USE le_village;

SELECT
ville.nom AS ville,
region.nom AS region,
pays.nom AS pays
FROM ville
INNER JOIN region ON ville.region_id = region.id
INNER JOIN pays ON region.pays_id= pays.id
```
| pays | region | ville |
|---|---|---|
| France | Bretagne | Rennes |
| France | Bretagne | Brest |


# Bonus: pseudo-code for dbdiagram
<img src="../img/dbdiagram.svg" width="200">  

[dbdiagram](https://dbdiagram.io/home) 
**dbdiagram prompt:**


```
Table pays {
  id int [pk, not null, increment]
  nom VARCHAR(255) [not null]
}
Table region {
  id int [pk, not null, increment]
  nom VARCHAR(255) [not null]
  pays_id int [not null]
}
Table ville {
  id int [pk, not null, increment]
  nom VARCHAR(255) [not null]
  region_id int [not null]
}
Ref: "pays"."id" < "region"."pays_id"
Ref: "region"."id" < "ville"."region_id"
```
