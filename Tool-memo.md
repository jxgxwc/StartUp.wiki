## HTML validator　检查HTML潜在的问题
https://validator.w3.org/nu/?showsource=yes&doc=https://jxgxwc.github.io/intro-html

## AWS费用计算（2018年9月）
https://hacknote.jp/archives/43300/

## LEMP(python) for ubuntu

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
安装python用的web开发框架（↓三大框架）  
Django → 功能全面  
Flask → 小巧灵活，适合DIY  
Tornado → 非阻塞式服务器，速度快
