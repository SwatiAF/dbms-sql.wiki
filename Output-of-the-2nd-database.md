```
select customer_name
from depositor d, accounts a, branch b
where b.branch_city='Bangalore'
group by d.customer_name
having count(distinct b.branch_name) = (select count(branch_name) from branch where branch_city='Bangalore');
```

```
mysql> select customer_name
    -> from depositor d, accounts a, branch b
    -> where b.branch_city='Bangalore'
    -> group by d.customer_name
    -> having count(distinct b.branch_name) = (select count(branch_name) from branch where branch_city='Bangalore');
+---------------+
| customer_name |
+---------------+
| Abhi          |
| Harsh         |
| Kiran         |
| Shiv          |
| Sourabh       |
| Srikanth      |
| Trupti        |
+---------------+
7 rows in set (0.01 sec)
```
```
mysql> select *
    -> from depositor d, accounts a, branch b
    -> where b.branch_city='Bangalore'
    -> group by d.customer_name
    -> having count(distinct b.branch_name) = (select count(branch_name) from branch where branch_city='Bangalore');
+--------+---------------+-----------------+---------------+--------+---------------+---------+-------------+-------------+--------+
| accno  | customer_name | customer_street | customer_city | accno  | branch_name   | balance | branch_name | branch_city | assets |
+--------+---------------+-----------------+---------------+--------+---------------+---------+-------------+-------------+--------+
| 123006 | Abhi          | RVilas          | Bangalore     | 123011 | ShahabadCross |    7798 | Basavangudi | Bangalore   |  12345 |
| 123009 | Harsh         | RingRoad        | Gulbarga      | 123001 | Koramagala    |  120056 | Basavangudi | Bangalore   |  12345 |
| 123011 | Kiran         | OmNagarRoad     | Gulbarga      | 123005 | OldRTO        |  456976 | Basavangudi | Bangalore   |  12345 |
| 123010 | Shiv          | BullTempleRoad  | Bangalore     | 123001 | Koramagala    |  120056 | Basavangudi | Bangalore   |  12345 |
| 123001 | Sourabh       | ITILayout       | Bangalore     | 123005 | OldRTO        |  456976 | Koramagala  | Bangalore   |  54956 |
| 123002 | Srikanth      | BullTempleRoad  | Bangalore     | 123005 | OldRTO        |  456976 | Koramagala  | Bangalore   |  54956 |
| 123004 | Trupti        | SedamRoad       | Gulbarga      | 123005 | OldRTO        |  456976 | Koramagala  | Bangalore   |  54956 |
+--------+---------------+-----------------+---------------+--------+---------------+---------+-------------+-------------+--------+
7 rows in set (0.00 sec)
```


