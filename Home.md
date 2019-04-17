Welcome to the mini-movie-database wiki!

* How to create table for this sample
```
(login in postgresql)

create table players (id int primary key, picture varchar(255), name varchar(255), technique int, stroke int, serve int, stamina int, speed int, total int);

insert into players values(1, '001.jpg', 'Tina', 100, 100, 100, 100, 100, 500);

DEFAULT nextval（ 'hibernate_sequence'）

create sequence shironeko_player_seq_id;
```
