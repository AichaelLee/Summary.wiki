
# SQL Server事务的隔离级别和锁
  当用户并发尝试访问同一数据的时，SQL Server尝试用锁来隔离不一致的数据和使用隔离级别查询数据时控制一致性(数据该如何读取)，说起锁就会联想到事务，事务是一个工作单元，包括查询／更新数据和数据定义。
## 锁
### 锁类型
在SQL Server中，根据资源的不同，锁分为以下三种类型：
    行锁：是SQL Server中数据级别中粒度最小的锁级别，行锁根据表是否存在聚集索引，分为键值锁和标识锁
    页锁：针对某个数据页添加的锁，在T-SQL语句中，使用了页锁就不会在使用相同类型的行锁，反之依然，在对数据页加锁后，无法在对其添加不兼容的锁
    表锁：添加表锁则无法添加与其不兼容的页å锁和行锁
### 锁模式
   共享锁(S)：发生在数据查找之前，多个事务的共享锁之间可以共存
   排他锁(X)：发生在数据更新之前，排他锁是一个独占锁，与其他锁都不兼容
   更新锁(U)：发生在更新语句中，更新锁用来查找数据，当查找的数据不是要更新的数据时转化为S锁，当是要更新的数据时转化为X锁
   意向锁：发生在较低粒度级别的资源获取之前，表示对该资源下低粒度的资源添加对应的锁，意向锁有分为：意向共享锁(IS) ，意向排他锁(IX)，意向更新锁(IU)，共享意向排他锁(SIX)，共享意向更新锁(SIU)，更新意向排他锁(UIX)
   共享锁／排他锁／更新锁一般作用在较低级别上，例如数据行或数据页，意向锁一般作用在较高的级别上，例如数据表或数据。锁是有层级结构的，若在数据行上持有排他锁的时候，则会在所在的数据页上持有意向排他锁. 在一个事务中，可能由于锁持有的时间太长或个数太多，出于节约资源的考虑，会造成锁升级
   除了上述的锁之外，还有几个特殊类型的锁，例如架构锁，架构锁包含两种模式，架构稳定锁(Sch-S)和架构更新锁(Sch-M) ,架构稳定锁用来稳定架构，当查询表数据的时候，会对表添加架构稳定锁，防止架构发生改变。当执行DDL语句的时候，会使用架构更新锁，确保没有任何资源对表的占用。大数据量的表避免执行DDL操作，这样会造成架构更新锁长时间占用资源，影响其他操作,除非必要不然不要执行DDL语句，如在必要的情况下添加字段，需要先给字段初始化，在设置为非空

### 锁的兼容性
# 事务的隔离级别
## 事务
事务是一个工作单元，包含查询／修改数据以及修改数据定义的多个活动的组合，说起事务就需要提起事务的四个基本特性ACID：
   原子性：事务要么全部成功，要么全部失败。
   一致性：事务为提交前或者事务失败后，数据都和未开始事务之前一致
   隔离性：事务与事务之间互不干扰
   持久性：事务成功后会被永久保存起来，不会在被回滚
## 隔离级别
事务的隔离级别控制并发用户的读取和写入的行为，即不同的隔离界别对锁的控制方式不一样，隔离级别主要分为两种类型：悲观并发控制和乐观并发控制，悲观并发控制有：READ UNCPOMMITTED ／ READ COMMITTED (会话默认) ／REPEATABLE READ ／ SERIALIZABLE . 乐观并发控制主要以在Tempdb中创建快照的方式来实现，有：SNAPSHOT 和 READ COMMITTED SHAPSHOT,也被称为基于行版本的控制的隔离级别。
### READ UNCOMMITTED
此隔离级别的主要特点是可以读取其他事务中未提交更改的数据，该隔离级别下请求查询的数据不需要共享锁，这样对于请求的行正在被更改，不会出现阻塞，这就造成了脏读.此隔离级别是最低的隔离级别，并发性良好，但是对于数据的一致性方面有缺陷，在一些不重要的查询中可以采用这种方式
### READ COMMITTED
此隔离级别可以看作是对READ UMCOMMITTED 隔离级别的升级，解决带了脏读的问题，主要方式是对应查询数据的请求需要先请求共享锁定，由于锁之间的兼容性，造成阻塞，但是该模式也会带来一个问题那就是不可重复读，在同一事务中的两个相同的查询 查出来的结果不一致，主要是因为该隔离级别对应共享锁并不会一致保持，在两条查询语句之间是没有锁存在的，这样其他事务就是更新数据

> 查看当前阻塞状态，连接信息，阻塞语句等其他信息:
```sql
SELECT request_session_id,resource_type,resource_database_id,DB_NAME(resource_database_id) AS dbname,resource_associated_entity_id,request_mode,request_status FROM sys.dm_tran_locks
```
会话55的请求状态为WAIT，也就是阻塞状态，图中54为UPDATE操作的DML正在持有一个更新锁(X).进一步查看进程的相关信息，运行如下代码

SELECT session_id,most_recent_session_id,connect_time,last_read,last_write, most_recent_sql_handle FROM sys.dm_exec_connections WHERE session_id IN (54,55)
可以看到各个进程的连接时间，最后一次读取时间和最后一次写入时间，和对应的T-SQL语句，要想查看具体的语句信息请运行如下代码
SELECT session_id,text FROM sys.dm_exec_connections CROSS APPLY sys.dm_exec_sql_text(most_recent_sql_handle) AS A WHERE session_id IN (54,55)
可以具体的查看到执行语句，要想知道具体某个会话阻塞原因，即正在等待哪个会话的资源，运行如下语句
SELECT session_id,blocking_session_id,command,text,database_id,wait_type,wait_resource,wait_time FROM sys.dm_exec_requests cross apply sys.dm_exec_sql_text(sql_handle)
WHERE blocking_session_id > 0

### REPEATABLE READ
### SERIALIZABLE

**表级锁**

`postgres`
```sql
begin transaction
LOCK table m_商品グループ
in ACCESS EXCLUSIVE  MODE
insert into m_商品グループ(商品グループCD,商品グループ,商品カテゴリCD,最終更新日時)
values ('1988','test','22','2018-01-05 16:50:30.000')
commit 
rollback
```
`sqlserver`
```sql
begin transaction
  SELECT * FROM dbo.M_商品グループ WITH (TABLOCKX)
   where 最終更新日時>'2018-01-05 16:50:20.000'
```

## 事务隔离级别


https://www.cnblogs.com/knowledgesea/p/3714417.html
事务属性之隔离级别(isolation level)
SqlServer查询：
DBCC USEROPTIONS
Postgres查询：
show default_transaction_isolation;


postgres查询事务锁：
http://blog.csdn.net/pg_hgdb/article/details/79403439
http://blog.csdn.net/rudygao/article/details/49334001

sqlserver:
https://www.cnblogs.com/retop/p/7073432.html






SELECT request_session_id,resource_type,resource_database_id,DB_NAME(resource_database_id)AS dbname,resource_associated_entity_id,request_mode,request_status
FROM sys.dm_tran_locks


/****** SSMS の SelectTopNRows コマンドのスクリプト  ******/
SELECT *
  FROM [chiyodaDB].[dbo].[T_発注書]
  where id = '388191'


SELECT session_id,text FROM sys.dm_exec_connections CROSS APPLY sys.dm_exec_sql_text(most_recent_sql_handle) AS A WHERE session_id =51



## upsert 性能问题：
only pure insert and no delete :
Inseration operation consume 4156ms
Inseration operation consume 4349ms
Inseration operation consume 3968ms
 Inseration operation consume 3934ms
 Inseration operation consume 4292ms
 
=>4157

ifexist update
Inseration operation consume 4407ms
Inseration operation consume 4355ms
Inseration operation consume 4554ms
Inseration operation consume 4704ms
Inseration operation consume 4660ms
=>4438

**6%**

5000:
pure insert:
Inseration operation consume 16166ms
 Inseration operation consume 16483ms
 Inseration operation consume 16626ms
 
=>16425
 
 
 
upsert:
Inseration operation consume 23238ms
Inseration operation consume 24421ms
Inseration operation consume 25328ms
=>24329
**30%**

https://m.aliyun.com/yunqi/articles/74420


1.标准流程
2.受配置影响还是事务呢？
3.花费时间又没有关系
4 


# SQLSERVER:
```sql
INSERT dbo.M_商品カテゴリ_削除(商品カテゴリCD,削除日時)
SELECT [dbo].[M_商品グループ].商品グループCD,getDate() FROM [dbo].[M_商品グループ]
```
## postgres create t_発注書_同期時間テーブル
```sql
create table 同期テーブル(同期テーブル名 varchar(50), 最終同期日時 timestamp,更新日時 timestamp,
primary key (同期テーブル名,最終同期日時))
```
## 创建ｌｏｇ表：
```sql
create table M_商品カテゴリ_削除 (商品カテゴリCD varchar(5),削除日時 datetime ,primary key (商品カテゴリCD,削除日時))

create table SelectedLog(id int identity(1,1),constraint pkid primary key (id),lastUpdatedTime timestamp not null)
```
## 创建触发器：
```sql
USE [chiyodaDB]
GO
/****** Object:  Trigger [dbo].[M_商品カテゴリ__削除]    Script Date: 2018/03/02 16:13:26 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
ALTER　TRIGGER [dbo].[M_商品カテゴリ__削除]
ON [dbo].[M_商品カテゴリ]
FOR DELETE 
AS
INSERT dbo.M_商品カテゴリ_削除(商品カテゴリCD,削除日時)
SELECT DELETED.商品カテゴリCD,getDate() FROM DELETED


create trigger deletedLog
on dbo.M_商品カテゴリ
for delete 
as
insert dbo.SelectedLog(lastUpdatedTime,tableName,deletedFlg,deletedID) 
values 
((select getDate()),'dbo.M_商品カテゴリ','true',(select 商品カテゴリCD from deleted))
```

## 从SqlServer表中取得需要同期的数据： 
**查询当前时间２０分钟内的所有数据：**
```sql
 select * from dbo.M_商品カテゴリ
 where 最終更新日時 Between
 (select getDate()) 
 and 
(select dateadd(MINUTE,-20,GETDATE()))
```
**去掉上次已经同期了的数据，筛选得到本次需要同期的数据：**
```sql
 select * from (
 select * from dbo.M_商品カテゴリ

  where 最終更新日時 Between (select getDate()) and (select dateadd(MINUTE,-20,GETDATE()))
)
where 最終更新日時 > 
(select top 1 lastUpdatedTime from dbo.SeletedLog 
where tableName='dbo.M_商品カテゴリ' 
and 
deletedFlg = 'false' 
order by desc)
```
## 得到上次同期完至本次同期之间已经被删除的数据的primaryKey：
```sql
select deletedId as ID
where tableName = 'dbo.M_商品カテゴリ' 
and 
deletedFlg = 'true'
and
lastUpdatedTime >
 (select top 1 lastUpdatedTime from dbo.SeletedLog where tableName='dbo.M_商品カテゴリ' and deletedFlg = 'false' order by desc)
```


# POSTGRES:

## 删除数据：
```sql
delete from m_商品カテゴリ where id=id
```

##　更新需要更新的数据：
```sql
MSSDao.update
```
##　插入新数据：
```sql
insert into XX values (?,?) 
```


java heap space：关掉了javaw.exe
postgres中的copy语句
大量数据的插入问题


关于copyTode wen        http://www.postgres.cn/docs/9.3/sql-copy.html


https://tech.meituan.com/



