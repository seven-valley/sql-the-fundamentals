# Lab 5 - The World of Cats with a foreign key
<img src="../img/num/five.webp" width="100">
<img src="../img/db-svg/05-chat-couleur.png" width="400">
Getting started with the commands:  
    
<code>INNER JOIN</code>    
<code>LEFT JOIN</code>    

<img src="../img/xl/02-tp-chat.png" width="600">

  
![maincoon](../img/tp/tp1/maincoon.webp)
![siamois](../img/tp/tp1/siamois.webp)
![bengal](../img/tp/tp1/bengal.webp)
![scottish](../img/tp/tp1/scottish.webp)



# Goals:
:one: Create the database **spa**  
:two: Create the table **chat** (cat)  
:three: Create the table **couleur** (colour)  
:four: Insert the data  
:five: Display the cats with their eye colours using <code>INNER JOIN</code>
| id | nom | yeux | age |
|---|---|---|---|
| 1 | Maine coon | marron | 20 |
| 2 | Siamois | bleu | 15 |
| 3 | Bengal | marron | 18 |
| 4 | Scottish Fold | marron | 10 | 

:six: Display the cats with their eye colours, including the domestic cat, using <code>LEFT JOIN</code>  
tip: https://www.w3schools.com/sql/func_sqlserver_coalesce.asp
| id | nom | yeux | age |
|---|---|---|---|
| 1 | Maine coon | marron | 20 |
| 2 | Siamois | bleu | 15 |
| 3 | Bengal | marron | 18 |
| 4 | Scottish Fold | marron | 10 | 
| 5 | Domestique | PAS DE COULEURS | 21 | 

:seven: Display the cat that has no eye colour
| id | nom | age |
|---|---|---|
| 5 | Domestique | 21 | 

:eight: Display the number of cats per eye colour
| couleur | nb_chat |
|---|---|
| marron | 3 |
| bleu | 1 |

:nine: Display the number of cats per eye colour, including the colour "vert" (green)
| couleur | nb_chat |
|---|---|
| marron | 3 |
| bleu | 1 |
| vert | 0 |


**10** Display the average number of eye colours assigned per cat **BONUS** :cactus::cactus::cactus::cactus:  
| moyenne_couleur_yeux |
|---|
| 1.3333 |
