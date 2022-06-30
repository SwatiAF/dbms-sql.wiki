```
/*sname of suppliers who supply every red part*/
select sname
from suppliers 
where sid IN 
	(select sid 
	from catalog
	where pid IN 
		(select pid
		from parts
		where color='red'));
```

```
select  s.sid
from parts p, catalog c, supplier s
where c.sid = s.sid and p.pid = c.pid
group by (cost)
having
 
select avg(cost)
from parts p, catalog c, supplier s
where s.sid = c.sid and p.pid = c.pid
group by s.sname
having cost > avg(
select c.cost
from parts p, catalog c
where c.pid = p.pid and c.pid = '301');



select p.pname
from parts p, catalog c, supplier s
where s.sid = c.sid and p.pid = c.pid
group by s.sname 
having c.cost > avg (c.cost) IN 
	(select c.cost
	from parts p, catalog c
	where c.pid = p.pid and c.pid = '301');
```

```
/*Error*/
select p.pname
from parts p, catalog c, suppliers s
where s.sid = c.sid and p.pid = c.pid
group by s.sname
having c.cost > 
	(select avg(c.cost)
	from parts p, catalog c 
    where p.pid = c.pid
		(select p.pname 
		from parts p
		where c.pid = p.pid and c.pid = '20005'));
```