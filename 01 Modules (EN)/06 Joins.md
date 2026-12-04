# Module 06 - Joins 
<a href="../00 PDF Files - Course Materials (EN)/06 Joins.pdf">
  <img src="../img/mod/m6.webp" width="300">
</a>  
<br>
<a href="../00 PDF Files - Course Materials (EN)/06 Joins.pdf">
The PDF: 06 Joins
</a> 
   <br> <br>  
     
- Setting up an <code>INNER JOIN</code>
- Setting up a <code>LEFT JOIN</code>
- Setting up a <code>RIGHT JOIN</code>
- Using <code>COUNT()</code> and <code>GROUP BY</code> with <code>INNER JOIN</code>
- Using <code>COUNT()</code> and <code>GROUP BY</code> with <code>LEFT JOIN</code>
  <br> <br>
**relational model**  
<img src="../img/db-svg/04-fruit.png" width="400">
  
<img src="../img/xl/01-salade.png" width="600">

  
## Setting up an INNER JOIN
_Linking 2 tables with <code>INNER JOIN</code>_  

 
<img src="../img/tp/td6/inner0.png" width="800">  

### Setting it up in 4 steps
_Building an <code>INNER JOIN</code> in 4 steps_ 
   
:one: I select the table I start from with <code>FROM</code>.  
<img src="../img/tp/td6/inner1.png" width="800">  

:two: I select table 2, the one I am aiming for: the table I want to reach.  
<img src="../img/tp/td6/inner2.png" width="800">  

:three: I select the field of table 1 (for example)  
_I look at the join and the fields linked to each other_  
<img src="../img/tp/td6/inner3.png" width="800">  

:four: I select the linked field of table 2 
<img src="../img/tp/td6/inner4.png" width="800">  

----------------------------------------------

<img src="../img/tp/td6/inner.png" width="200"> <img src="../img/xl/01-salade.png" width="600">
  
[INNER JOIN documentation](https://www.w3schools.com/sql/sql_join_inner.asp)

**The complete query**
```sql
SELECT fruit.nom,couleur.nom 
FROM fruit 
INNER JOIN couleur ON fruit.couleur_id = couleur.id;
```
**Result**
| fruit.nom | couleur.nom  |
|---|---|
| pomme | rouge |
| poire | vert |
 


----------------------------------------------

### Using AS for clearer reading

```sql
USE salade_de_fruits;

SELECT f.nom AS fruit,c.nom AS couleur
FROM fruit AS f
INNER JOIN couleur AS c on f.couleur_id = c.id;
```

**Result**
| fruit | couleur  |
|---|---|
| pomme | rouge |
| poire | vert |
----------------------------------------------

  
## Setting up the LEFT JOIN
We can simply replace <code>INNER</code> with <code>LEFT</code>
  
<img src="../img/tp/td6/left.png" width="200">   <img src="../img/xl/01-salade.png" width="600"> 

[LEFT JOIN documentation](https://www.w3schools.com/sql/sql_join_left.asp)

```sql
USE salade_de_fruits;

SELECT 
fruit.nom AS fruit,
couleur.nom AS nom
FROM fruit 
LEFT JOIN couleur ON fruit.couleur_id = couleur.id;
```
**Result**
| fruit | couleur  |
|---|---|
| pomme | rouge |
| poire | vert |
| cerise | null |

## Setting up the RIGHT JOIN 
<img src="../img/tp/td6/right.png" width="200">   <img src="../img/xl/01-salade.png" width="600"> 

[RIGHT JOIN documentation](https://www.w3schools.com/sql/sql_join_right.asp)

```sql
USE salade_de_fruits;

SELECT 
fruit.nom AS fruit,
couleur.nom AS nom
FROM fruit 
RIGHT JOIN couleur ON fruit.couleur_id = couleur.id;
```
**Result**
| fruit | couleur  |
|---|---|
| pomme | rouge |
| poire | vert |
| null | bleu |


----------------------------------------------
----------------------------------------------

# Counting occurrences with INNER JOIN
_Using <code>COUNT()</code> and <code>GROUP BY</code> with <code>INNER JOIN</code>_
We want to know how many fruits each colour is linked to
 - we count (with <code>COUNT()</code>) the fruits, so the fruit IDs <code>f.id</code> OR <code>fruit.id</code>  
 - we group (with <code>GROUP BY</code>) by colour, so the colour IDs <code>c.id</code> OR <code>couleur.id</code>  

<img src="../img/tp/td6/inner.png" width="200">   <img src="../img/xl/01-salade.png" width="600"> 

```sql
USE salade_de_fruits;

SELECT c.nom AS couleur, COUNT(f.id) AS nb_fruit
FROM fruit AS f
INNER JOIN couleur AS c on f.couleur_id = c.id
GROUP BY (c.id);
```
**Result**
| couleur | couleur  |
|---|---|
| rouge | 1 |
| vert | 1 |

----------------------------------------------

# Counting occurrences with LEFT JOIN
We replace <code>INNER</code> with <code>LEFT</code>
This way we get all the colours

<img src="../img/tp/td6/left.png" width="200">   <img src="../img/xl/01-salade.png" width="600"> 

```sql
USE salade_de_fruits;

SELECT c.nom AS couleur, COUNT(f.id) AS nb_fruit
FROM fruit AS f
INNER JOIN couleur AS c on f.couleur_id = c.id
GROUP BY (c.id);
```
**Result**
| couleur | couleur  |
|---|---|
| rouge | 1 |
| vert | 1 |
| bleu | 0 |
