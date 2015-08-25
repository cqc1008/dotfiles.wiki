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