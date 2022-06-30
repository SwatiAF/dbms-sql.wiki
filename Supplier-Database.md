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
