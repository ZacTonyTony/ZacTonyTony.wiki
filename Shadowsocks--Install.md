##Shadowsocks Install 

##安装

`yum install python-setuptools && easy_install pip`

`pip install shadowsocks`

##配置文件

`vim /etc/shadowsocks.json`

```json
{
    "server":"172.31.1.116", /*服务器地址*/
    "server_port":443,       /*监听端口*/
    "local_port":1080,       /*客户端监听端口*/
    "password":"SnaplingoSS",/*密码*/
    "timeout":600,
    "method":"AES-256-CFB"   /*加密方式*/
}
```

##添加
`vim /etc/supervisord.conf `

```config
[program:shadowsocks]
command=ssserver -c /etc/shadowsocks.json
autostart=true
autorestart=true
user=root
log_stderr=true
logfile=/var/log/shadowsocks.log
```
##启动

`systemctl start supervisord.service`
