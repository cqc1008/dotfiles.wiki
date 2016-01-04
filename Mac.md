# Command Line Tools
version > 10.10
$ xcode-select --install

# MySQL
$ mysql.server start/stop/status

# Python
$ sudo easy_install pip  

## virtualenv
$ sudo pip install virtualenv virtualenvwrapper  
修改~/.bash_profile或其它环境变量相关文件，添加以下语句  
export WORKON_HOME=$HOME/.virtualenvs  
export PROJECT_HOME=$HOME/Workspace/Python  
if [ [ -r /usr/local/bin/virtualenvwrapper.sh ] ]; then  
    source /usr/local/bin/virtualenvwrapper.sh  
else  
    echo "WARNING: Can't find virtualenvwrapper.sh"  
fi  
### QA
1.OSError: [Errno 1] Operation not permitted: '/tmp/pip-KLbwr2-uninstall  
$ sudo pip install virtualenvwrapper --upgrade --ignore-installed six  

$ mkvirtualenv testing  创建虚拟环境  
$ workon testing  在虚拟环境上工作  
$ deactivate  停止虚拟环境
$ rmvirtualenv testing  删除虚拟环境  
$ mkproject testing  创建testing项目和运行环境testing  
$ mktmpenv  创建临时运行环境  
$ lsvirtualenv  列出可用的运行环境  
$ lssitepackages  列出当前环境安装了的包  

## Django 1.9.1
$ mkproject mysite  
$ cd ../  
$ rm -rf mysite/  
$ django-admin.py startproject mysite  
$ cd mysite/  
$ pip freeze > requirements.txt  
$ python manage.py migrate  
$ python manage.py createsuperuser  
$ python manage.py runserver  

$ python manage.py startapp blog  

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