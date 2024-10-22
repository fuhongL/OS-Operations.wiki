1.出现报错，No package nodejs available，提示无可用安装包

![image](https://github.com/user-attachments/assets/b0e77296-3855-4460-a64b-8cc6cc3c0ece)

2.出现这个情况这边需要先将资源下载到本地仓
```
#提供的命令用于在使用 RPM 包管理器的系统上
curl --silent --location https://rpm.nodesource.com/setup_16.x | bash -

    curl: 这个命令行工具用于从服务器获取或发送数据。在这里，它用于下载 NodeSource 网站上的脚本。
    --silent: 此选项使 curl 在运行时保持静默，不显示进度或错误信息。
    --location: 此选项允许 curl 跟随任何发生的 HTTP 重定向。
    https://rpm.nodesource.com/setup_16.x: 这是 Node.js 16.x 版本的设置脚本的 URL。
    | bash -: 管道符 (|) 将 curl 命令的输出传递给 bash，后者将执行这个脚本
```
3.yum install nodejs安装

![image](https://github.com/user-attachments/assets/980cc2b5-68f9-4685-8a8b-0c8a051c102d)

4.检查版本 node -v

![image](https://github.com/user-attachments/assets/a9f2cee8-b9b2-49b2-9cbd-e6b394ee922c)
