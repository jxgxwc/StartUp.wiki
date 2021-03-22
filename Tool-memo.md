## [HTML validator](https://validator.w3.org/nu/?showsource=yes&doc=https://jxgxwc.github.io/intro-html)　  
用于检查HTML code的问题

## [不小心把apt-get进程杀掉了  ](https://qiita.com/jizo/items/9496496a3156dd39d91a)
症状：Could not get lock /var/lib/dpkg/lock - open (11: Resource temporarily unavailable)  
解决办法：sudo rm /var/lib/apt/lists/lock  
sudo rm /var/cache/apt/archives/lock

## [AWS费用计算（2018年9月）](https://hacknote.jp/archives/43300/)
* Webサーバー1台構成の1ヶ月間の見積もり  
> EC2 t3.small  ： 2,266円/月 ※ 2vCPU、メモリ2GB  
EBS SSD 50GB  ：   672円/月  
転送量 50GB    ：   784円/月  
==========================  
合計：            **_3,722円/月_**  
* Webサーバー2台、RDS 1台構成の1ヶ月間の見積もり  
> [Webサーバー 1台目]  
EC2 t3.small           ： 2,266円/月 ※ 2vCPU、メモリ2GB  
EBS SSD 50GB           ：   672円/月  
[Webサーバー 2台目]  
EC2 t3.small           ： 2,266円/月 ※ 2vCPU、メモリ2GB  
EBS SSD 50GB           ：   672円/月  
[DBサーバー(MySQL)]  
RDS db.t2.small        ： 4,333円/月 ※ 1vCPU、メモリ2GB  
汎用 (SSD) ストレージ 50GB ：   772円/月  
[ロードバランサ]  
ELB(Classic) 50GB      ： 2,294円/月   
転送量 50GB             ：   784円/月  
EC2間データ転送 50GB     ：    56円/月  
EC2-RDS間データ転送 50GB ：    56円/月  
======================================  
合計：                     **_14,171円/月_**

## [LEMP for ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-on-ubuntu-20-04-ja)

* 安装nginx  
sudo apt install nginx
* 确认nginx是否启动  
process: ps ax | grep nginx  
network: ss -natu | grep LISTEN  
webbrowser: 127.0.0.1:80  
* 安装mysql
sudo apt install mysql-server  
安装mysql security patch：sudo mysql_secure_installation  
确认mysql是否能正常进入：sudo mysql

* 安装python  
sudo apt install python3 （ubuntu自带）  
安装python用的web开发框架（↓[主流框架](https://www.zhihu.com/question/20706333)）  
Django → 功能全面  
Flask → 小巧灵活，适合DIY  
Tornado → 非阻塞式服务器，速度快

* 安装Django  
从[官网](https://www.djangoproject.com/download/)上下载最新版本  
pip install Django==3.1.7  
（弹出需先安装sudo apt install python3-pip提示，安装即可）  

## [Vitual Studio Code](https://qiita.com/yoshiyasu1111/items/e21a77ed68b52cb5f7c8)  
安装：sudo snap install --classic code  
卸载：sudo snap remove code  

##  [Django入门](https://docs.djangoproject.com/en/3.1/intro/tutorial01/)  
* 创建一个project：django-admin startproject mysite
* 运行web服务：python manage.py runserver
* 运行web app：python manage.py startapp polls （注：这里运行了一个polls的服务）  
* 与SQL交互：需要安装[mysqlclient](https://pypi.org/project/mysqlclient/)  
安装必要的库：sudo apt-get install python3-dev default-libmysqlclient-dev build-essential  
安装mysqlclient：pip install mysqlclient  
* 因为默认sql库是sqlite3，换mysql需要修改/mysite/setting.py里DATABASE的设定  
> [配置数据库](https://blog.csdn.net/lemontan123/article/details/81870430)：  
DATABASES={    
  'default':{  
      'ENGINE' :'django.db.backends.mysql',  
      'NAME':'数据库名',  
      'USER':'用户名',  
      'PASSWORD'：'数据库密码',  
      'HOST':'ip地址（可以是服务器也可以是本地）',  
      'PORT':'端口'  
  }  
}  


