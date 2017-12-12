### 一、遇到的问题：
(1)报错：
SALS has been selected, but SALS support is not compiled in
TLS has been selected, but TLS support is not compiled in
很明显是提示没有编译SALS、tls支持，需重新编译postfix，加入sals和tls支持。

步骤：
1、进入到postfix包目录
2、执行编译命令：
 make -f Makefile.init makefiles 'CCARGS=-DUSE_SASL_AUTH \
-DUSE_CYRUS_SASL -I/usr/include/sasl -DUSE_TLS' 'AUXLIBS=-L/usr/lib/sasl2 -lsasl2 -lssl -lcrypto'
3、执行命令：
make install 

(2)tail -f  /var/log/maillog
发现提示：authentication error
1、可能证书太旧了，用命令
locate ca-bundle.crt可以找出这个文件所在文件夹，这个文件可能需要更新了，但是可以拷贝一份最新的
上去，不替换旧的，而是新取一个名称，用于postfix配置，防止服务器有依赖于旧ca-bundle.crt
2、账号密码被修改了，这个要确认账号密码是否正确。

### 二、配置
3、vim /etc/postfix/main.cf添加配置：
relayhost = [xxx.xxx.xx.xxx]:587   
xxx.xxx.xx.xxx为用来转发的服务器ip

smtp_use_tls  = yes
smtp_tls_CApath = /usr/share/ssl/certs/
smtp_tls_CAfile = /usr/share/ssl/certs/ca-bundle.crt
smtp_sasl_tls_security_options = noanonymous

smtpd是收件的配置，所以网上找到的关于smtpd的配置不需要加，只需要配置smtp

重启
/usr/sbin/postfix reload



### 三、查看邮件发送日志：
tail -f  /var/log/maillog

### 四、为什么要更换本机服务器，使用远程邮件发送服务器？
本机的邮件发送之前有伪造其他邮箱发送，导致信誉变低。
例如本机是example.com  那邮件发送人肯定要是xxx@example.com，
而不能伪造成xxx@gmail.com，这样会导致邮件服务器信誉变低，邮件会被退回，或丢到垃圾箱

### 五、邮件发送没有kdim签名？
需要在远程邮件发送服务器上安装kdim扩展

### 六：不知道本机用什么软件发送邮件？
查看端口被哪个进程占用，得到进程pid 2996
## lsof -i:25        
ps -ef | grep 2996
得出发邮件程序为postfix
root      2996     1  0 Aug19 ?        00:00:46 /usr/libexec/postfix/master
## 查看网关状态：
netstat -na|grep 25   

red hat不支持lsof.
## 查看端口占用情况命令：
方法一：
ps -ef |grep 80  
方法二：
netstat -anp |grep :80  
方式三：
lsof -i:80  

方式四：
netstat -tunlp |grep :80  

方式五：
netstat -an |grep :80  


查看安装的包
rpm -qa | grep 包名

