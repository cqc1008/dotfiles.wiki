#Memcached
##Install Memcached Server
Dependencies  
libevent  
$ sudo yum install -y libevent libevent-devel  
$ sudo yum install -y memcached  
$ sudo systemctl enable memcached  
防火墙设置  
$ firewall-cmd --zone=public --add-port=11211/tcp --permanent  
$ firewall-cmd --zone=public --add-port=11211/udp --permanent  
$ firewall-cmd --reload  
使用telnet查看所有keys的方法  
$ telnet 127.0.0.1 11211  
> stats items  # command  
> STAT items:1:number 1  
> ...  
> END  
> stats cachedump 1 0  # command  
> ITEM da:sss [5 b; 1440571615 s]  
> END  
> get da:sss  # command  
> ...  
> END  

#Telnet
##Install Telnet
$ sudo yum install -y telnet  

# Rails on RVM
$ rvm gemset create aaa  
$ rvm gemset use aaa
$ gem install rails
$ rails new aaa -B
$ cd aaa
$ rvm --ruby-version 2.2.1@aaa
编辑Gemfile
$ bundle install