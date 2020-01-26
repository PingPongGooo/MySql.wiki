
https://www.jianshu.com/p/276d59cbc529

一 安装前准备
```
1、检查是否已经安装过mysql，执行命令

rpm -qa | grep mysql

如果已经安装过。
执行删除命令
rpm -e --nodeps mysql-libs-5.1.73-5.el6_6.x86_64



2、查询所有Mysql对应的文件夹
whereis mysql

find / -name mysql

删除相关目录或文件

 rm -rf /usr/bin/mysql /usr/include/mysql /data/mysql /data/mysql/mysql 


3、检查mysql用户组和用户是否存在，如果没有，则创建

cat /etc/group | grep mysql
cat /etc/passwd |grep mysql
groupadd mysql

useradd -r -g mysql mysql

4、从官网下载是用于Linux的Mysql安装包

```

二 安装Mysql

```
1、在执行wget命令的目录下或你的上传目录下找到Mysql安装包：mysql-5.7.24-linux-glibc2.12-x86_64.tar.gz

执行解压命令：

tar xzvf mysql-5.7.24-linux-glibc2.12-x86_64.tar.gz

ls

mysql-5.7.24-linux-glibc2.12-x86_64
mysql-5.7.24-linux-glibc2.12-x86_64.tar.gz

解压完成后，可以看到当前目录下多了一个解压文件，移动该文件到/usr/local/下，并将文件夹名称修改为mysql。

如果/usr/local/下已经存在mysql，请将已存在mysql文件修改为其他名称，否则后续步骤可能无法正确进行。

执行命令如下：


mv mysql-5.7.24-linux-glibc2.12-x86_64 /usr/local/
cd /usr/local/
mv mysql-5.7.24-linux-glibc2.12-x86_64 mysql

如果/usr/local/下不存在mysql文件夹，直接执行如下命令，也可达到上述效果。

mv mysql-5.7.24-linux-glibc2.12-x86_64 /usr/local/mysql

2、在/usr/local/mysql目录下创建data目录

mkdir /usr/local/mysql/data

3.更改mysql目录下所有的目录及文件夹所属的用户组和用户，以及权限

chown -R mysql:mysql /usr/local/mysql
chmod -R 755 /usr/local/mysql

4、编译安装并初始化mysql,务必记住初始化输出日志末尾的密码（数据库管理员临时密码）

cd /usr/local/mysql/bin
./mysqld --initialize --user=mysql --datadir=/usr/local/mysql/data --basedir=/usr/local/mysql

5、运行初始化命令成功后，输出日志如下：
记录日志最末尾位置root@localhost:后的字符串，此字符串为mysql管理员临时登录密码。

((/s1h8Iq/BT


6、编辑配置文件my.cnf，添加配置如下

[root@localhost bin]#  vi /etc/my.cnf

[mysqld]
datadir=/usr/local/mysql/data
port = 3306
sql_mode=NO_ENGINE_SUBSTITUTION,STRICT_TRANS_TABLES
symbolic-links=0
max_connections=400
innodb_file_per_table=1
#表名大小写不明感，敏感为
lower_case_table_names=1


7、启动mysql服务器

 /usr/local/mysql/support-files/mysql.server start



#查询服务
ps -ef|grep mysql
ps -ef|grep mysqld

#结束进程
kill -9 PID

#启动服务
 /usr/local/mysql/support-files/mysql.server start

8、添加软连接，并重启mysql服务

ln -s /usr/local/mysql/support-files/mysql.server /etc/init.d/mysql 
ln -s /usr/local/mysql/bin/mysql /usr/bin/mysql
service mysql restart

9、登录mysql，修改密码(密码为步骤5生成的临时密码)

mysql -u root -p
Enter password:
mysql>set password for root@localhost = password('yourpass');


10、开放远程连接

mysql>use mysql;
msyql>update user set user.Host='%' where user.User='root';
mysql>flush privileges;


11、设置开机自动启动


1、将服务文件拷贝到init.d下，并重命名为mysql
[root@localhost /]# cp /usr/local/mysql/support-files/mysql.server /etc/init.d/mysqld
2、赋予可执行权限
[root@localhost /]# chmod +x /etc/init.d/mysqld
3、添加服务
[root@localhost /]# chkconfig --add mysqld
4、显示服务列表
[root@localhost /]# chkconfig --list

```


### 客户端连接mysql服务器

通过命令行面板连接
```
local：本地
host: 主机    -h
username: 用户名  -u
password: 密码  -p
port: 端口     -p
```

```
mysql -h127.0.0.1 -P3306 -uroot -proot  明文密码

mysql -h127.0.0.1 -P3306 -uroot -p  密文
``` 

```
exit; 退出
quit;
\q;
```


### 数据库操作

```
显示数据库： show databases
 安装 MySQL后，MySql 自带了 4 个数据库
1.information_schema： 存储了MYSQL服务器管理数据库的信息
2.performance_schema: Mysql5.5新增的表，用来保存数据库服务器性能的参数
3.mysql： Mysql系统数据库，保存的登录用户名，密码，以及每个用户的权限等等。
4. test： 给用户学习和测试的数据库。

```

```
创建数据库
create database [if not exists] 数据库名 [字符编码]
```

```
删除数据库
drop database [if exists] 数据库名

```

```
显示创建数据的sql语句
show create database stu;
```

```
修改数据库
修改数据库的字符编码

alter database 数据库名  charset=字符编码

```

```
选择数据库

use 数据库名
```

```
显示所有表

show tables

```

```
创建表

create  table [if not exists] 表名(
   字段名 数据类型 [null] [not null] [auto_increment][primary key] [comment], 
   字段名 数据类型 [default]
)engine
```

```
显示创建表的语句
show create table 表名


```

```
查看表结构
desc[ribe]  表名

```

```

```