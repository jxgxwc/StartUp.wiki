> Mysql port：3306  

* 查看host名、user名、密码hash：  
SELECT Host, User, authentication_string FROM mysql.user;

* 创建用户  
create user 'dj'@'localhost' identified by 'Django123!';  
* 查看用户权限  
show grants for dj;
* 赋予用户权限（新用户无任何权限）  
grant select, update on db_name.* to 'hoge_user'@'localhost';  
* 删除用户
drop user 'dj@localhost';  
* 查看database  
show databases;
* 创建database  
create database dj_database;  
* 选择database
use dj_database;  
* 查看所选database的tables  
show tables;


