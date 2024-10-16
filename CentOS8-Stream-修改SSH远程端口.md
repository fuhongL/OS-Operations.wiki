1.sshd配置文件的位置 /etc/ssh/shhd_config

2.修改Port字段后的数字即可

![image](https://github.com/user-attachments/assets/c4d383f1-7152-4a5e-b8b3-f1f89b83a37e)

3.修改防火墙规则（如果系统防火墙已关闭请忽略，此处以firewalld防火墙为例）
```
systemctl status firewalld ，查看防火墙状态,显示runing表示已经激活
![image](https://github.com/user-attachments/assets/6e2ca96e-79aa-4505-8d98-a23a73902559)
firewall-cmd --permanent --add-port=12009/tcp
firewall-cmd --reload
firewall-cmd --list-all
![image](https://github.com/user-attachments/assets/95d3bdb5-d453-4d80-a77b-4f5991c68749)

```