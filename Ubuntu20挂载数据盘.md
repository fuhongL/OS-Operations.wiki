1.首先在已有的系统中挂载新数据盘需要新建一个目录 :mkdir /www,这里以www文件夹为例子，这样后续一般的网页文件都可以放到这里

2.利用lsblk查看是否存在当前磁盘,查看需要挂载的磁盘为vdb

![image](https://github.com/user-attachments/assets/6c914adf-8898-46f5-8c65-c328adafc4d5)

3.分区

fdisk /dev/vdb

![image](https://github.com/user-attachments/assets/eba9812c-1abe-404c-bcba-6f1a1e2de538)
```
  输入 n 创建新分区。
  输入 p 创建主分区。
  按照提示输入分区号和起始、结束扇区，或者直接使用默认设置。
  输入 w 保存更改并退出。
```
![image](https://github.com/user-attachments/assets/6cd1e0c9-4397-456b-866b-f333ec7e9493)

4.格式化分区

 将新分区格式化为 ext4 文件系统（你可以根据需要选择其他文件系统）。
 mkfs.ext4 /dev/vdb1
![image](https://github.com/user-attachments/assets/93ed7a70-fd1b-491a-bb6f-73ae45eed858)

5创造挂载点 
```
  新建目录 ：mkdir -p /www
  挂载分区 ：mount /dev/vdb1 /www
  验证挂载 ：df -h

```
![image](https://github.com/user-attachments/assets/f9a63934-fb6a-45eb-a390-4f002c3ffb7c)
```
6.自动开机挂载
  备份 fstab 文件（以防止出错）：
  cp /etc/fstab /etc/fstab.bak
  输入内容到 /etc/fstab
 echo "/dev/vdb1   /www   ext4   defaults   0   2" >>/etc/fstab
7.测试挂载是否成功
  卸载：umount /www
  刷新：mount -a
  成功查看
```
![image](https://github.com/user-attachments/assets/a72de81b-349b-4da1-9dc8-33da1a9db434)
