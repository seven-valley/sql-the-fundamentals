# Lab 12 -Salika
Sakila: the 5 most rented films, then the 5 best customers

```sql
SELECT 
    f.title,
    COUNT(r.rental_id) AS nombre_locations
FROM film AS f
JOIN inventory AS i 
    ON f.film_id = i.film_id
JOIN rental AS r 
    ON i.inventory_id = r.inventory_id
GROUP BY f.film_id, f.title
ORDER BY nombre_locations DESC
LIMIT 5;
```
- Display the 5 best customers
```sql
SELECT
    c.customer_id,
    CONCAT(c.first_name, ' ', c.last_name) AS client,
    COUNT(r.rental_id) AS nb_locations
FROM customer c
JOIN rental r ON c.customer_id = r.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name
ORDER BY nb_locations DESC
LIMIT 5;
```

- Customers with their city and country
```sql
SELECT cu.first_name, cu.last_name, ci.city, co.country
FROM customer cu
JOIN address a ON cu.address_id = a.address_id
JOIN city ci ON a.city_id = ci.city_id
JOIN country co ON ci.country_id = co.country_id;
```
- Actors in a given film
```sql
SELECT a.first_name, a.last_name
FROM actor a
JOIN film_actor fa ON a.actor_id = fa.actor_id
JOIN film f ON f.film_id = fa.film_id
WHERE f.title = 'ACADEMY DINOSAUR';
```