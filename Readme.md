Task 1

```sql
SELECT `id`, `date`, YEAR(`date`) as year, MONTH(`date`) as month, DAY(`date`) as day FROM orders;
```

Task 2

```sql 
SELECT id, `date`, DATE_ADD(`date`, INTERVAL 1 DAY) FROM orders;
```

ask 3

```sql
SELECT id, `date`, UNIX_TIMESTAMP(`date`) FROM orders;
```

Task 4

```sql
SELECT COUNT(*) FROM orders WHERE `date` BETWEEN '1996-07-10 00:00:00' AND '1996-10-08 00:00:00';
```

Task 5

```sql 
SELECT id, `date`, JSON_OBJECT('id', `id`, 'date', `date`) as json FROM orders;
```