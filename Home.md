## ios detour ssr上网设置图解
软件2个设置：<br/>
1代理设置<br/>
2规则设置<br/>

***

![代理设置](https://github.com/wekan8/wekan/blob/master/ss1.png?raw=true)

***

ALL 所有类型走代理服务器<br/>
Direct 直连模式<br/>
***
![all](https://github.com/wekan8/wekan/blob/master/ss2.png?raw=true)
***
端口和密码查看自己后台。 shadowsocks 协议 建议在后台资料编辑中改为 compatible <br/>
更多服务器地址可以在wekan.co用户中心查看
***
![config](https://github.com/wekan8/wekan/blob/master/ss3.png?raw=true)
***
----------------------后台测试可用配置如下------------------------<br/>
端口<br/>
你自己的端口<br/>
密码<br/>
你自己的密码<br/>
自定义加密<br/>
rc4-md5<br/>
自定义协议<br/>
auth_sha1_v4_compatible<br/>
自定义混淆<br/>
tls1.2_ticket_auth_compatible<br/>
上次使用<br/>
2017-08-03 13:06:13<br/>

配置完毕后，勾选一个配置好的规则，如图中的ss日本<br/>
点击状态， 小伞，开启，顶部出现VPN标志，STOP,点击关闭。<br/>
***
![on](https://github.com/wekan8/wekan/blob/master/ss4.png?raw=true)
