## 开启root  
https://blog.csdn.net/wang_space/article/details/107144986  
## ssh开启root  
需要先完成开启root然后  
https://blog.csdn.net/john1337/article/details/109465781  
1. 设置root密码  
执行命令后，依次输入当前登录用户密码，要设置的root密码，确认root密码  
sudo passwd root  
2. 修改ssh配置文件  
如果没有安装ssh-server，执行安装命令，已经安装的跳过即可  
sudo apt install openssh-server  
修改配置文件  
sudo vim /etc/ssh/sshd_config  
在vim中搜索定位PermitRootLogin，可直接查找：  
/PermitRootLogin  
修改以下配置： 
33 #LoginGraceTime 2m  
34 #PermitRootLogin prohibit-password  
35 #StrictModes yes  
36 #MaxAuthTries 6  
37 #MaxSessions 10  
修改为： 
 LoginGraceTime 2m  
 PermitRootLogin yes  
 StrictModes yes  
 #MaxAuthTries 6  
 #MaxSessions 10  
3. 重启ssh，使配置生效  
sudo service ssh restart  
现在可是使用root用户登录ssh了！！！