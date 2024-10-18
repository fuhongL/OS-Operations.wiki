1.一般服务器会扩容IP，这个时候会多添加一些IP的

2.网卡配置文件位置 ，/etc/netplan/

![image](https://github.com/user-attachments/assets/aac4d9a2-2c0c-48a5-ab26-3d2c60766175)

3.修改配置文件，vi ，提加一个IP，但是还是一个网关，可以设置多个按照顺序对应即可

原

![image](https://github.com/user-attachments/assets/6ec55e8f-f252-4f44-aee0-1ed4a4b4ae56)

新

![image](https://github.com/user-attachments/assets/613f89ba-cec1-430f-b47b-530542c340f0)


参考：https://blog.csdn.net/qq_44740145/article/details/126222236