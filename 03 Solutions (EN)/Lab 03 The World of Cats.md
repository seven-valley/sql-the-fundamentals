# Lab 3 - The World of Cats
## :warning: The solution
<img src="../img/c.webp" width="100"> <img src="../img/num/three.webp" width="100">  

| id | nom | yeux | age |
|---|---|---|---|
| 1 | Maine coon | marron | 20 |
| 2 | Siamois | bleu | 15 |
| 3 | Bengal | marron | 18 |
| 4 | Scottish Fold | marron | 10 |
  
![maincoon](/img/tp/tp1/maincoon.webp)
![siamois](/img/tp/tp1/siamois.webp)
![bengal](/img/tp/tp1/bengal.webp)
![scottish](/img/tp/tp1/scottish.webp)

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
:five: - Display the cat(s) whose name contains 'sia'  
:six: - Display the cat(s) whose name contains 'a'  
:seven: - Display the average age of the cats  
:eight: - Display the number of cats in the table   
:nine: - Display the number of cats with brown eyes (marron)   
**10** - Display the cat with the shortest lifespan with <code>LIMIT</code> & <code>ORDER BY</code>  
**11** - Display the cat with the longest lifespan with <code>LIMIT</code> & <code>ORDER BY</code>    
**12** - Display the number of cats per eye colour    $\color{red}{\text{[BONUS]}}$    
**13** - Add the data from an Excel file   $\color{red}{\text{[BONUS]}}$   

# The solution:
:one: - Add the data  
```sql
USE zoo;
-- empty the table
TRUNCATE chat;
-- INSERT THE DATA
INSERT INTO chat (nom,yeux,age)
VALUES
('maine coon','marron',20),
('siamois','bleu',15),
('bengal','marron',18),
('scottish Fold','marron',10);
```

:two: - Display the cat with id 2 
| id | nom | yeux | age |
|---|---|---|---|
| 2 | Siamois | bleu | 15 |
```sql
USE zoo;
SELECT 
    id, nom, yeux, age 
FROM chat 
WHERE id=2;
```  
:three: - Sort the cats by name and by age  

| id | nom | yeux | age |
|---|---|---|---|
| 3 | Bengal | marron | 18 |
| 1 | Maine coon | marron | 20 |
| 4 | Scottish Fold | marron | 10 |
| 2 | Siamois | bleu | 15 |
```sql
USE zoo;
SELECT
    id,nom,yeux,age
FROM chat
ORDER BY nom,age;
``` 
:four: - Display the cats that live between 11 and 19 years  
| id | nom | yeux | age |
|---|---|---|---|
| 3 | Bengal | marron | 18 |
| 2 | Siamois | bleu | 15 |
```sql
USE zoo;
SELECT 
    nom, age 
FROM chat 
WHERE age >=11
AND age <=19;
``` 
:five: - Display the cat(s) whose name contains 'sia'
| id | nom | yeux | age |
|---|---|---|---|
| 2 | Siamois | bleu | 15 |
```sql
USE zoo; 
SELECT 
    nom, age 
FROM chat  
WHERE nom LIKE 'sia%';
``` 
:six: - Display the cat(s) whose name contains 'a'
| id | nom | yeux | age |
|---|---|---|---|
| 1 | Maine coon | marron | 20 |
| 2 | Siamois | bleu | 15 |
| 3 | Bengal | marron | 18 |
```sql
USE zoo; 
SELECT 
    nom, age 
FROM chat  
WHERE nom LIKE '%a%';
```
:seven: - Display the average age of the cats 
| age_moyen |
|---|
| 15.7500 |
```sql
USE zoo;
SELECT 
    AVG(age) AS age_moyen
FROM chat; 
```
:eight: - Display the number of cats in the table
| nb_chat |
|---|
| 4 |   
```sql
USE zoo;
SELECT 
    COUNT(id) AS nb_chat
FROM chat; 
```

:nine: - Display the number of cats with brown eyes (marron)
| couleur | nb_chat |
|---|---|
| marron | 3 |
```sql
USE zoo;
SELECT
    yeux AS couleur,
    COUNT(id) AS nb_chat
FROM chat
WHERE yeux ='marron'
GROUP BY (yeux);
```
**10** - Display the cat with the shortest lifespan with <code>LIMIT</code> & <code>ORDER BY</code>    
| id | nom | yeux | age |
|---|---|---|---|
| 4 | Scottish Fold | marron | 10 |
  
```sql
USE zoo;
SELECT
id,
nom,
yeux,
age
FROM chat
ORDER BY AGE ASC
LIMIT 1;
```
  
**11** - Display the cat with the longest lifespan with <code>LIMIT</code> & <code>ORDER BY</code>      
| id | nom | yeux | age |
|---|---|---|---|
| 1 | Maine coon | marron | 20 |
```sql
USE zoo;
SELECT
id,
nom,
yeux,
age
FROM chat
ORDER BY AGE DESC
LIMIT 1;
```

12 - Display the number of cats per eye colour
| couleur | nb_chat |
|---|---|
| marron | 3 |
| bleu | 1 |
```sql
USE zoo;
SELECT
    yeux AS couleur,
    COUNT(id) AS nb_chat
FROM chat
GROUP BY (yeux);
```

