mysql数据库的启动和关闭
1.mysql启动方式
/etc/ini.d/mysql start
[mysql其实是一个shell脚本，里面是掉用到的mysqld_safe命令启动的]

2.查看3306端口状态
ss -lnt | grep 3306

3.关闭mysql
<1>/etc/ini.d/mysql stop
<2>pkill mysql   危险 有可能导致数据丢失
<3> killadll mysql  危险 同上
<4>mysqladmin -uroot -ppeng shutdown
<5>kill信号量

mysql数据库常见管理应用
1.创建数据库
create database <数据库名>  注意库名不能以数字开头

2.创建数据库时指定编码集
create database oldboy; 默认数据库配置，相当于创建拉丁字符集数据库
create database oldboy_gbk DEFAULT character set gbk collate gbk_chinese_ci;
create database oldboy_utf8 character set outfit collate utf8_general_ci;
<collate 是字符集的校验编码>

显示数据库
1.show databases [like … ]; 查看所有数据库
2.show database(); 查看当前数据库

删除数据库
drop database <数据库名>;

连接数据库
use <数据库名>

查表
show tables;

删除系统多余的帐号
drop user ’用户名’@‘地址’;
【注意】：
如果drop 删除不了（一般是特殊字符或大写），可以用下面的方式删除
delete from mysql.user where user=‘root’ and host=‘old boy’;
flush privileges;   刷新权限