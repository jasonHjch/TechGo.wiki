## 1. 语言
### 1.1 Python
### 1.2 C++
### 1.3 GO
## 2. 工具
### [2.1 ZooKeeper](https://github.com/jasonHjch/TechGo/wiki/ZooKeeper%E5%AD%A6%E4%B9%A0)
### 2.2 Redis
### 2.3 Mysql
### 2.4 ES
### 2.5 Nginx
### 2.6 HTTP/HTTPS
1. HTTP和HTTPS的区别
2. HTTP GET和POST的区别
3. HTTP1.0\1.1\2.0的区别
4. 常见请求头
5. 地址栏输入URL发生了哪些动作
6. HTTPS的工作原理
7. 常见的状态码
8. Cookie和Session的区别

***
Cookie
cookie实际上是一小段文本信息。客户端请求服务器，如果服务器需要记录该用户状态，就使用response向客户端浏览器颁发一个cookie，客户端浏览器会把cookie保存起来，当浏览器再次请求访问该网站时，浏览器把请求的网站连同该cookie一同提交给服务器，服务器检查该cookie，以此来辨认用户状态。

简单来说，cookie的工作原理可总结如下：
1，client连接server
2，client生成cookie（有效期）,再次访问时携带cookie
3, server根据cookie的信息识别用户身份

Session
Session是服务器端使用的一种记录客户端状态的机制，使用上比Cookie简单一些。同一个客户端每次和服务端交互时，不需要每次都传回所有的 Cookie 值，而是只要传回一个 ID，这个 ID 是客户端第一次访问服务器的时候生成的，而且每个客户端是唯一的。这样每个客户端就有了一个唯一的 ID，客户端只要传回这个 ID 就行了，这个 ID 通常是 name为 JSESIONID 的一个 Cookie。Session依据这个id来识别是否为同一用户（只认ID不认人）。

区别：
cookie数据存放在客户的浏览器上，session数据放在服务器上。
cookie不是很安全，别人可以分析存放在本地的COOKIE并进行COOKIE欺骗
考虑到安全应当使用session。
session会在一定时间内保存在服务器上。当访问增多，会比较占用你服务器的性能
考虑到减轻服务器性能方面，应当使用COOKIE。
单个cookie保存的数据不能超过4K，很多浏览器都限制一个站点最多保存20个cookie。

### 2.7 TCP/IP
## 3. 系统
### 3.1 内存管理
### 3.2 文件系统/IO
### 3.3 任务调度
### 3.4 进程和线程
## 4. 设计能力
### 4.1 OOP
### 4.2 典型的设计规范
## 5. 算法和编程
### 5.1 刷题

