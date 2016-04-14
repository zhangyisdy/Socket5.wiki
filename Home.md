Welcome to the Socket5 wiki!
Sockets for shadowsock server:

intstall:

Debian / Ubuntu:

apt-get install python-pip pip install shadowsocks CentOS:

yum install python-setuptools && easy_install pip pip install shadowsocks

使用:

ssserver -p 8000 -k password -m rc4-md5

放到后台运行

ssserver -p 8000 -k password -m rc4-md5 -d start ssserver -p 8000 -k password -m rc4-md5 -d stop

使用配置文件 $ vim /etc/shadowsocks.json

{ "server":"0.0.0.0", "server_port":8888, "local_port":1080, "password":"f36hh0eee0abad", "timeout":600, "method":"rc4-md5" } ssserver -c /etc/shadowsocks.json -d start

监控：supervisor

pip install supervisord 把centos下面的文件到相应位置 centos/supervisord.conf --> /etc/supervisord.conf centos/supervisord.d/ --> /etc/supervisord.d centos/supervisord --> /etc/init.d/supervisord

$ chmod +x /etc/init.d/supervisord $ chkconfig supervisord on $ service supervisord start

http://ip:9999

用户名：baby 密码: hibaby

可对进程进行监控