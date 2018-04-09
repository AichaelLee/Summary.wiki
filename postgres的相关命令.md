** 使用psql命令登录PostgreSQL控制台。
> psql
> psql -U postgres -d mabuchi_db_dev


pg_dump -U postgres -t m_code  mydb2  >cqqqo.sql
pg_dump -U postgres -t m_function_role  mabuchi_db_dev >cqqqaaaao.sql

C:\Program Files\PostgreSQL\9.6\bin>


select * from pg_stat_activity;
```  
CREATE SEQUENCE user_id_seq
START WITH 1
INCREMENT BY 1
NO MINVALUE
NO MAXVALUE
CACHE 1;
alter table m_user alter column user_id set default nextval('user_id_seq');
```


http://www.ruanyifeng.com/blog/2013/12/getting_started_with_postgresql.html