# Module 05 - Setting up the foreign key constraint

<a href="../00 PDF Files - Course Materials (EN)/05 The Foreign Key Constraint.pdf">
  <img src="../img/mod/m5.webp" width="300">
</a>  
<br>
<a href="../00 PDF Files - Course Materials (EN)/05 The Foreign Key Constraint.pdf">
The PDF: 05 The Foreign Key Constraint
</a> 

<br>
<br>
     
<img src="../img/tp/td5/jointure.png" width="600">
  
<img src="../img/xl/01-salade.png" width="600">

# Foreign key relationship:
**Many to One** and **One to Many**
    
A fruit has only one colour: <code>Many to One</code>  
A colour is shared by several fruits: <code>One to Many</code> 


## A foreign key?
- It is the primary key of another table.
- Setting up a foreign key **integrity constraint**:
  - it checks that the id being added is an existing primary key id.  
  - The foreign key <code>couleur_id</code> of the fruit table must match the primary key <code>id</code> of couleur  

:one: $\color{red}{\text{Foreign key constraint violation 1}}$
--------------------------
I cannot delete a colour  
if its primary key is used as a foreign key
  
<img src="../img/tp/td5/violation-1.png" width="600"><br>
  
:warning:  This query is blocked  
```sql
DELETE FROM couleur WHERE id=1;
```
:two: $\color{red}{\text{Foreign key constraint violation 1}}$
--------------------------
I cannot insert a foreign key   
that does not exist as a primary key  
<img src="../img/tp/td5/violation-2.png" width="600"><br>

:warning:  This query is blocked  
```sql
INSERT INTO fruit (nom,couleur_id) VALUES ('banane',4);
```
:three: $\color{red}{\text{Foreign key constraint violation 2}}$
--------------------------
I cannot delete a table whose primary keys are linked to a foreign key  
I must delete fruit first   
that does not exist as a primary key  
<img src="../img/tp/td5/violation-3.png" width="600"><br>

:warning:  This query is blocked  
```sql
DROP TABLE couleur;
```
:four: $\color{red}{\text{Foreign key constraint violation 3}}$
--------------------------

## Creating the tables, version 1:
**Version 1**: the foreign key is defined inside the <code>fruit</code> table

```sql
DROP DATABASE IF EXISTS salade_de_fruits;
CREATE DATABASE salade_de_fruits CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE salade_de_fruits;
# -------------------

CREATE TABLE couleur (
  id INT NOT NULL AUTO_INCREMENT,
  nom VARCHAR(30) NOT NULL,
  CONSTRAINT pk_couleur PRIMARY KEY(id)
)ENGINE=InnoDB;


-- add the foreign key constraint inside the fruit table
CREATE TABLE fruit (
  id INT NOT NULL AUTO_INCREMENT,
  nom VARCHAR(30) NOT NULL,
  couleur_id INT  NULL,
    CONSTRAINT pk_couleur PRIMARY KEY(id),
    # Version 1: the foreign key is defined inside the fruit table
    CONSTRAINT fk_couleur FOREIGN KEY (couleur_id) REFERENCES couleur(id)
)ENGINE=InnoDB;
```
<img src="../img/tp/td5/fk.png" width="800">
  

## Creating the tables, version 2 (best practice) :heart_eyes: :
**Version 2**: the foreign key is defined outside the tables with <code>ALTER TABLE</code>
  


```sql
DROP DATABASE IF EXISTS salade_de_fruits;
CREATE DATABASE salade_de_fruits CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE salade_de_fruits;
# -------------------

CREATE TABLE couleur (
  id INT NOT NULL AUTO_INCREMENT,
  nom VARCHAR(30) NOT NULL,
  CONSTRAINT pk_couleur PRIMARY KEY(id)
)ENGINE=InnoDB;

CREATE TABLE fruit (
  id INT NOT NULL AUTO_INCREMENT,
  nom VARCHAR(30) NOT NULL,
  couleur_id INT  NULL,
    CONSTRAINT pk_fruit PRIMARY KEY(id)
)ENGINE=InnoDB;

-- add the foreign key constraint
ALTER TABLE fruit ADD CONSTRAINT fk_couleur FOREIGN KEY fruit(couleur_id) REFERENCES couleur(id);

```
<img src="../img/tp/td5/alter.png" width="800">
  

## For more clarity, write it on several lines
Details of creating the integrity constraint with <code>ALTER TABLE</code>
```sql
# ALTER TABLE "the table that contains the foreign key" 
# ADD CONSTRAINT "the label (name) of the foreign key" 
# FOREIGN KEY "the table that contains the foreign key(the foreign key field)" 
# REFERENCES "the table that contains the primary key(the primary key field)
ALTER TABLE fruit 
ADD CONSTRAINT fk_couleur 
FOREIGN KEY fruit(couleur_id)
REFERENCES couleur(id)
```



# Adding the data
<img src="../img/xl/01-salade.png" width="600">

```sql
USE salade_de_fruits; 

INSERT INTO couleur (nom) VALUES 
('rouge'),
('vert'),
('bleu');

INSERT INTO fruit (nom,couleur_id) 
VALUES 
('pomme',1),
('poire',2),
('cerise',NULL);
```

## ON DELETE CASCADE
<img src="../img/cascade.jpg" width="200">

By default we have:
```sql
ON DELETE RESTRICT;
```
```sql
ALTER TABLE fruit 
ADD CONSTRAINT fk_couleur 
FOREIGN KEY fruit(couleur_id)
REFERENCES couleur(id)
 ON DELETE RESTRICT;
```

We can set couleur_id to NULL:
```sql
ON DELETE SET NULL;
```
```sql
ALTER TABLE fruit 
ADD CONSTRAINT fk_couleur 
FOREIGN KEY fruit(couleur_id)
REFERENCES couleur(id)
 ON DELETE SET NULL;
```



:warning: We can delete all the fruits linked to this colour
```sql
ON DELETE CASCADE;
```
```sql
ALTER TABLE fruit 
ADD CONSTRAINT fk_couleur 
FOREIGN KEY fruit(couleur_id)
REFERENCES couleur(id)
 ON DELETE CASCADE;
```




# Bonus: pseudo-code for dbdiagram
<img src="../img/dbdiagram.svg" width="200">  

[dbdiagram](https://dbdiagram.io/home) 
**dbdiagram prompt:**
```
Table fruit {
  id INT [pk, not null]
  nom VARCHAR(30) [not null]
  couleur_id INT [ null]
}
Table couleur {
  id INT [pk, not null]
  nom VARCHAR(30) [not null]
}
Ref: "couleur"."id" < "fruit"."couleur_id"
```
