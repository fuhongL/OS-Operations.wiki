1.网卡的文件配置和CentOS7大致一样

2.具体配置

![image](https://github.com/user-attachments/assets/7c3214ee-898a-41e9-aa2b-d675db6572bf)

3.重启网卡
```
查看网络接口：
首先，列出所有网络接口，找出需要重启的接口名称：
nmcli device status
重启网卡：
假设你要重启的接口名称为 eth0，可以使用以下命令：

nmcli device disconnect eth0
nmcli device connect eth0
```