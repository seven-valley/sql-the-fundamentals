# Lab 3 The World of Cats - part 2
<img src="../img/num/three.webp" width="100"> 
Getting started with the commands:  
  
<code>INSERT INTO</code>    
<code>SELECT</code>    
   
| id | nom | yeux | age |
|---|---|---|---|
| 1 | Maine coon | marron | 20 |
| 2 | Siamois | bleu | 15 |
| 3 | Bengal | marron | 18 |
| 4 | Scottish Fold | marron | 10 |
  
![maincoon](../img/tp/tp1/maincoon.webp)
![siamois](../img/tp/tp1/siamois.webp)
![bengal](../img/tp/tp1/bengal.webp)
![scottish](../img/tp/tp1/scottish.webp)

## As a reminder, here is the table structure
```sql
DROP DATABASE IF EXISTS zoo;
CREATE DATABASE zoo CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE zoo;

CREATE TABLE IF NOT EXISTS chat(
 id INT NOT NULL AUTO_INCREMENT,
 nom VARCHAR(50) NOT NULL,
 yeux VARCHAR(20) NOT NULL,
 age INT NOT NULL,
 CONSTRAINT pk_chat PRIMARY KEY (id)
)ENGINE=INNODB;
```

:one: - Add the data  
:two: - Display the cat with id 2  
:three: - Sort the cats by name and by age  
:four: - Display the cats that live between 11 and 19 years  
:five: - Display the cat(s) whose name starts with 'sia'  
:six: - Display the cat(s) whose name contains 'a'  
:seven: - Display the average age of the cats with <code>AVG</code> [w3schools doc](https://www.w3schools.com/sql/func_mysql_avg.asp)  
:eight: - Display the number of cats in the table   
:nine: - Display the number of cats with brown eyes (marron)  
**10** - Display the cat with the shortest lifespan with <code>LIMIT</code> & <code>ORDER BY</code>     
**11** - Display the cat with the longest lifespan with <code>LIMIT</code> & <code>ORDER BY</code>     
**12** - Display the number of cats per eye colour    $\color{red}{\text{[BONUS]}}$    :cactus::cactus:  with <code>COUNT()</code> and <code>GROUP BY</code> [w3schools doc](https://www.w3schools.com/mysql/mysql_groupby.asp)  
**13** - Add the data from an Excel file   $\color{red}{\text{[BONUS]}}$ :cactus::cactus::cactus:   
- Convert the <code>.xls</code> file to <code>.csv</code>  

|nom|yeux|age|
|---|---|---|
|Sphynx|bleu|15|
|Munchkin cat|vert|12|
|American Curl|marron|10|

# Expected results
:two: - Display the cat with id 2 
| id | nom | yeux | age |
|---|---|---|---|
| 2 | Siamois | bleu | 15 |
  
:three: - Sort the cats by name and by age  

| id | nom | yeux | age |
|---|---|---|---|
| 3 | Bengal | marron | 18 |
| 1 | Maine coon | marron | 20 |
| 4 | Scottish Fold | marron | 10 |
| 2 | Siamois | bleu | 15 |

:four: - Display the cats that live between 11 and 19 years  
| id | nom | yeux | age |
|---|---|---|---|
| 3 | Bengal | marron | 18 |
| 2 | Siamois | bleu | 15 |

:five: - Display the cat(s) whose name contains 'sia'
| id | nom | yeux | age |
|---|---|---|---|
| 2 | Siamois | bleu | 15 |  

:six: - Display the cat(s) whose name contains 'a'
| id | nom | yeux | age |
|---|---|---|---|
| 1 | Maine coon | marron | 20 |
| 2 | Siamois | bleu | 15 |
| 3 | Bengal | marron | 18 |

:seven: - Display the average age of the cats 
| age_moyen |
|---|
| 15.7500 |

:eight: - Display the number of cats in the table
| nb_chat |
|---|
| 4 |   

:nine: - Display the number of cats with brown eyes (marron)
| couleur | nb_chat |
|---|---|
| marron | 3 |

**10** - Display the cat with the shortest lifespan with <code>LIMIT</code> & <code>ORDER BY</code>    
| id | nom | yeux | age |
|---|---|---|---|
| 4 | Scottish Fold | marron | 10 |
    
**11** - Display the cat with the longest lifespan with <code>LIMIT</code> & <code>ORDER BY</code>      
| id | nom | yeux | age |
|---|---|---|---|
| 1 | Maine coon | marron | 20 |


**12** - Display the number of cats per eye colour
| couleur | nb_chat |
|---|---|
| marron | 3 |
| bleu | 1 |



**13** Add the data from an Excel file
- Convert the <code>.xls</code> file to <code>.csv</code>  

|nom|yeux|age|
|---|---|---|
|Sphynx|bleu|15|
|Munchkin cat|vert|12|
|American Curl|marron|10|
