# Lab 6 - Films with Categories
<img src="../img/num/six.webp" width="100">

<img src="../img/db-svg/06-film_categ.png" width="600">
  

Getting started with the commands:  
  
<code>INNER JOIN</code>    
<code>LEFT JOIN</code> 

**film**
| id | titre | sortie | categ_id |
|---|---|---|---|
| 1 | STAR WARS | 1977/05/25 | 1 |
| 2 | THE MATRIX | 1999/06/23 | 1 |
| 3 | PULP FICTION | 1994/10/26 | 2 |
  
**categorie**
| id | nom | 
|---|---|
| 1 |  Science Fiction |
| 2 |  Thriller |

# Goals:
:one: Create the database **netflix**  
:two: Create the table **film**  
:three: Create the table **categ**  
:four: Insert the data  
:five: Display all the Science Fiction films
| id | titre | sortie | categorie |
|---|---|---|---|
| 1 | STAR WARS | 1977/05/25 | Science Fiction |
| 2 | THE MATRIX | 1999/06/23 | Science Fiction |

:six: Display the number of Science Fiction films
| categorie | nb_film |
|---|---|
| Science Fiction | 2 |

:seven: Display the number of films per category

| categorie | nb_film |
|---|---|
| Science Fiction | 2 |
| Thriller | 1 |
