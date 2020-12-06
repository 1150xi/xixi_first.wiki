# 一、目录
* 
# 二、官网下载安装包
## 1.选择版本
> 最好选择MySQL Community Server， 社区版本
  
<img src="https://github.com/1150xi/xixi_first/raw/main/markdown1_1.jpg" width = "400" height = "300" alt="图片名称" align=center />

**下载页面**  
[MySQL Community Downloads](https://dev.mysql.com/downloads/mysql/) 
***

## 2.选择版本号
> 推荐下载 5.7.23
<img src="https://github.com/1150xi/xixi_first/raw/main/markdown2_2.jpg" width = "400" height = "300" alt="图片名称" align=center />

***

# 三、安装MySQL
## （一）解压
解压到 <font  size=72>`C:\mysql`</font> 这个文件夹
## （二）添加环境变量
在系统变量新建一个变量，为了以后更好地访问，相当于快捷方式。
> 1填入 **MYSQL_HOME**

> 2填入 **C:\mysql\mysql-5.7.32-winx64** 

在系统变量的`path`变量，编辑，将`MYSQL_HOME`添加进去 
## （三）配置文件
打开 `C:\mysql\mysql-5.7.32-winx64`, 新建一个记事本文件，打开，重命名为 my.ini 
双击打开, 加入一下代码，保存
```
[mysql]  
# 设置 mysql 客户端默认字符集  
default-character-set=utf8 
 
[mysqld]  
#设置 3306 端口  
port = 3306
explicit_defaults_for_timestamp=true  

# 设置 mysql 的安装目录  
basedir=C:\mysql\mysql-5.7.32-winx64

# 设置 mysql 数据库的数据的存放目录  
datadir=C:\mysql\mysql-5.7.32-winx64/data

# 允许最大连接数  
max_connections=200  

# 服务端使用的字符集默认为 8 比特编码的 latin1 字符集  
character-set-server=utf8  

# 创建新表时将使用的默认存储引擎  
default-storage-engine=INNODB
```
## （四）安装命令以及服务
### 1. 方式一：通过windows Powershell打开
#### 创建默认的数据库
> 同时按住`win + x`, 打开windows powershell 管理员模式

> cd C:\mysql\mysql-5.7.32-winx64\bin

> 输入命令 : `mysqld --initialize-insecure --user=mysql` 创建data文件，这个data文件是和bin同级的

> 这个文件的作用是创建了一个默认的数据库，用户名为 root， 密码为空。

#### 安装服务
```
mysqld install 
``` 

#### 进入服务
```
net start mysql
```

#### 进入数据库
```
mysqld -u root -p
```
-u表示用户名，-p表示密码。出现 passward直接回车，密码为空
出现这个表示，成功

#### 修改密码
```
ALTER USER 'root'@'localhost' IDENTIFIED BY 'new_password';
```

new_password换为自己的密码， 我换为123456。

#### quit为退出， net stop mysql 为关闭服务器
### 2. 方式二： 通过在命令行cmd 初始化
#### 管理员身份打开cmd，切换目录到 
```
C:\mysql\mysql-5.7.32-winx64\bin
```
#### 初始化数据库
```
mysql -initialize -console

```
执行完会输出root用户的密码，比如
```
...
2020-12-06T06:50:39.970696Z 1 [Note] A temporary password is generated for root@localhost: 0tA97u:o1fMs
...
```
0tA97u:o1fMs 就是初始密码。

#### 输入以下命令：
```
mysqld install
```

#### 启动以下命令
```
net start mysql
```
#### (5.7.x可能需要)初始化data目录，输入完以下命令再初始化 `net start mysql`
```
cd C:\mysql\mysql-5.7.32-winx64\bin
mysqld --initialize-insecure 
``` 