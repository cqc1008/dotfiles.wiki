# Command Line Tools
version > 10.10
$ xcode-select --install

# MySQL
$ mysql.server start/stop/status

# PHP
## QA
1. 配置虚拟主机后访问站点提示 403  
在虚拟主机中添加如下配置  
<Directory /Users/mac/Workspace/PHP/apple_store>  
    Options Indexes  
    Require all granted  
</Directory>  
2. 访问 MySQL 提示 2002  
$ sudo mkdir /var/mysql  
$ sudo ln -s /tmp/mysql.sock /var/mysql/mysql.sock  