# Lab 7 - CRM Customer Relationship Management
Managing a company's quotes and invoices
    
<img src="../img/num/seven.webp" width="100">

[Print the relational model](../img/model-crm.pdf)
  
**Scoville scale 100,000**  :underage:  
[Scoville scale](https://en.wikipedia.org/wiki/Scoville_scale)  
3 chilis :cactus::cactus::cactus:  
  
 $\color{red}{\text{Goal: write queries :one: and :two:, the rest is BONUS}}$
## Relational model
<img src="../img/db-svg/08-crm.png" width="800">

## The pitch:
The customer has a project  
Depending on the project, we offer them several quotes (devis)  
They approve a quote  
We send them an invoice (facture)  
  



## The customers
|Customer|version|Project|quote|amount|
|---|---|---|---|---|
|Mairie de Rennes|1|Creation de site internet|DEV2100A|3 000 euros|
|Mairie de Rennes|2|Creation de site internet|DEV2100B|5 000 euros|
|Neo Soft|1|Logiciel CRM|DEV2100C|5 000 euros|
|Sopra|1|Logiciel de devis|DEV2100D|3 000 euros|
|Accenture|1|Site internet ecommerce|DEV2100E|5 000 euros|
|Neo Soft|1|logiciel ERP|DEV2100F|2 000 euros|
|Amazon|1|logiciel Gestion de Stock|DEV2100G|1 000 euros|

## The invoices
|Invoice|quote|info|total|Customer|date|payment|
|---|---|---|---|---|---|---|
|FA001|DEV2100A|Site internet partie 1|1 500 euros|Mairie de Rennes|01/09/2023|01/10/2023|
|FA002|DEV2100A|Site internet partie 2|1 500  euros|Marie de Rennes|20/09/2023||
|FA003|DEV2100C|Logiciel CRM|5 000 euros|Neo Soft|01/02/2024||
|FA004|DEV2100D|Logiciel devis|3 000  euros|Sopra|03/03/2024|03/04/2024|
|FA005|DEV2100E|Site internet ecommerce|5 000 euros|Accenture|01/03/2023||
|FA006|DEV2100F|logiciel ERP |2 000 euros|Neo Soft|01/03/2023||
  
_(Dates are day/month/year. Mairie de Rennes = Rennes City Hall; site internet = website; logiciel = software; devis = quote; gestion de stock = stock management; partie = part.)_

   

# Part 1
- Create the database with 4 tables 
- Add the data 
```sql
DROP DATABASE IF EXISTS my_crm;
CREATE DATABASE my_crm CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE my_crm;


CREATE TABLE client (
 id INT NOT NULL AUTO_INCREMENT,
 nom VARCHAR(255) NOT NULL,
 CONSTRAINT pk_client PRIMARY KEY (id)
)ENGINE=INNODB;

CREATE TABLE projet(
 id INT NOT NULL AUTO_INCREMENT,
 client_id INT NOT NULL,
 nom VARCHAR(255) NOT NULL,
 CONSTRAINT pk_projet PRIMARY KEY (id)
)ENGINE=INNODB;

CREATE TABLE devis(
 id INT NOT NULL AUTO_INCREMENT,
 version INT NOT NULL,
 reference VARCHAR(10) NOT NULL,
 prix FLOAT NOT NULL,
 projet_id INT NOT NULL,
 CONSTRAINT pk_devis PRIMARY KEY (id)
)ENGINE=INNODB;

CREATE TABLE facture(
 id INT NOT NULL AUTO_INCREMENT,
 reference VARCHAR(10) NOT NULL,
 info VARCHAR(255) NOT NULL,
 total FLOAT NOT NULL,
 date_crea DATE NOT NULL,
 date_paiement DATE NULL,
 devis_id INT NOT NULL,
 CONSTRAINT pk_facture PRIMARY KEY (id)
)ENGINE=INNODB;

-- fk_client in the projet table
ALTER TABLE projet 
ADD CONSTRAINT fk_client 
FOREIGN KEY projet(client_id) 
REFERENCES client(id);

-- fk_projet in the devis table
ALTER TABLE devis 
ADD CONSTRAINT fk_projets 
FOREIGN KEY devis(projet_id) 
REFERENCES projet(id);

-- fk_devis in the facture table
ALTER TABLE facture 
ADD CONSTRAINT fk_devis 
FOREIGN KEY facture(devis_id) 
REFERENCES devis(id);

###############################
# Add the data  
###############################

INSERT INTO client (nom) VALUES 
	('Mairie de Rennes'),
	('Neo Soft'),
	('Sopra'),
	('Accenture'),
	('Amazon');
INSERT INTO projet (nom, client_id) VALUES
	('Création de site internet', 1),
	('Logiciel CRM', 2),
	('Logiciel de devis', 3),
	('Site internet e-commerce', 4),
	('Logiciel ERP', 2),
	('Logiciel gestion de stock',5);

INSERT INTO devis (version,reference, prix, projet_id) VALUES
	('1','DEV2100A', 3000, 1),
	('2','DEV2100B', 5000, 1),
	('1','DEV2100C', 5000, 2),
	('1','DEV2100D', 3000, 3),
	('1','DEV2100E', 5000, 4),
	('1','DEV2100F', 2000, 5),
	('1','DEV2100G', 1000, 6);

INSERT INTO facture (reference,info,total,devis_id,date_crea,date_paiement)	
    VALUES
	('FA001', 'site internet partie 1', 1500, 1, '2023-09-01','2023-10-01'),
	('FA002', 'site internet partie 2', 1500, 1, '2023-09-20',null),
	('FA003', 'logiciel CRM', 5000, 3, '2024-02-01',null),
	('FA004', 'logiciel devis', 3000, 4, '2024-03-03','2024-04-03'),
	('FA005', 'site ecommerce', 5000, 5, '2023-03-01',null),
	('FA006', 'logiciel ERP', 2000, 6, '2023-03-01',null);
```  
 
# Part 2
:one: Display all invoices with the customer names  
:two: Display the number of invoices per customer  
:three: Display the revenue per customer  
:four: Display the total revenue    
:five: Display the total of invoices awaiting payment   
:six: Display the overdue invoices  
:seven: Add a penalty of 2 euros per day overdue  

----------------------------------------------------------------

:one: Display all invoices with the customer names  
| ref | client | info | total | date | paiement | 
|--- |--- |--- |--- |--- |--- |
|FA001|Mairie de Rennes |site internet partie 1	|1500|2023-09-01|2023-10-01|
|FA002|Mairie de Rennes |site internet partie 2	|1500|2023-09-20||	
|FA003|Neo Soft |logiciel CRM|5000|2024-02-01||	
|FA004|Sopra |logiciel devis|3000|2024-03-03|2024-04-03||
|FA005|Accenture |site ecommerce|5000|2023-03-01| |	
|FA006|Neo Soft|	logiciel ERP|2000|2023-03-01| |	   
 
:two: Display the number of invoices per customer   
_Display 0 invoices if there are none_    
| client | nb_factures|
|--- |--- |
|Mairie de Rennes |2|
|Neo Soft |2|
|Sopra |1|
|Accenture |1 |
|Amazon |0|
  
:three: Display the revenue per customer     
| client | ca_par_client |
|--- |--- |
|Mairie de Rennes |3000|
|Neo Soft |7000|
|Sopra |3000|
|Accenture |5000 |
|Amazon| |
  
:four: Display the total revenue with <code>SUM()</code> to add up the fields [w3schools SUM()](https://www.w3schools.com/mysql/mysql_count_avg_sum.asp)  
| ca_total |
|--- |
|18000|
    
:five: Display the total of invoices awaiting payment   
| total_factures |
|--- |
|13500|
          
:six: Display the overdue invoices        
30 days max  
With the number of days overdue  
With <code>DATEDIFF()</code> to calculate the days overdue [w3schools DATEDIFF()](https://www.w3schools.com/sql/func_mysql_datediff.asp)  
and with <code>NOW()</code> [w3schools NOW()](https://www.w3schools.com/sql/func_mysql_now.asp)       
| facture | nb_jour |
|--- |--- |
|FA0002 |413|
|FA0003 |279|
|FA0005 |616|
|FA0006 |616|

:seven: Display the overdue invoices **with the customer name**   
30 days max  
With the number of days overdue 
|client| facture | nb_jour |
|--- |--- |--- |
|Mairie de Rennes|FA0002 |413|
|Neo Soft|FA0003 |279|
|Accenture|FA0005 |616|
|Neo Soft|FA0006 |616|  

:eight: Add a penalty of 2 euros per day overdue  
|client| facture | nb_jour |penalite|
|--- |--- |--- |--- |
|Mairie de Rennes |FA002 |413 |826 euros|
|Neo Soft |FA003 |279 |558 euros|
|Accenture |FA005 |616 |1232 euros|
|Neo Soft |FA006 |616 |1232 euros|

:nine: Starting from question :three:, display the average revenue per customer :cactus::cactus::cactus::cactus:   
| moyenne_ca_client |
|---|
| 4500 |

# Part 3: build a relational model
  **[OPTIONAL]**  
:shipit: Build the relational model on dbdiagram and provide the prompt  
[dbdiagram](https://dbdiagram.io/home)    
<img src="../img/dbdiagram.svg" width="200">  
