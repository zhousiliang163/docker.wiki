
### 1. [Dockerfile指令](http://www.tuicool.com/articles/vqAVRrE)
### 2. [创建自己的 Docker 基本映像 ](https://linux.cn/article-5427-1.html)  
### 3. [Docker常用命令 ](http://blog.csdn.net/we_shell/article/details/38368137)
### 4.基本配置更改  
```
本文做的实验环境为centos
vim /etc/sysconfig/docker
OPTIONS='--registry-mirror=http://9zkjjecg.mirror.aliyuncs.com'
systemctl restart docker.service  
```