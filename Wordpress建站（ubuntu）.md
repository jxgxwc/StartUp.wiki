[参考来源](https://blog.csdn.net/wf632856695/article/details/81629128)
## 下载与解压  
wget http://wordpress.org/latest.tar.gz  
tar -xzvf latest.tar.gz  
## 创建Mysql的账户  
创建DB：CREATE DATABASE wordpress;  
创建用户：CREATE USER wordpress@localhost IDENTIFIED BY 'your password';  
赋予权限：GRANT ALL PRIVILEGES ON wordpress.* TO wordpress@localhost;  
刷新权限：FLUSH PRIVILEGES;  
## 配置WP设置文件  
cp /root/wordpress/wp-config-sample.php /root/wordpress/wp-config.php  
code /root/wordpress/wp-config.php  
→修改的内容包括DB_NAME，DB_USER，DB_PASSWORD以及下面的[auth等key](https://api.wordpress.org/secret-key/1.1/salt/)  
## 配置Nginx  
cp -r /root/wordpress/* /var/www/html  
根据需要赋予权限：chown -R www-data:www-data /var/www/html  
（用sudo cp的话不要也行）
