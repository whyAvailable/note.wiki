# 部分命令
## 查看运行中的容器
sudo docker ps
## 查看所有容器(包括停止的)
sudo docker ps -a
## 停止容器
sudo docker stop 容器id
## 删除所有未运行的容器
sudo docker rm $(sudo docker ps -a -q)
## 删除指定容器
sudo docker rm 容器id
## 查看日志(看启动失败原因等)
sudo docker logs 容器id
## 查看镜像版本
docker image inspect (docker image名称):latest|grep -i version  
eg:  
docker image inspect openzipkin/zipkin:latest|grep -i version  
docker images  ubuntu  列出本地ubuntu镜像
## 启动时绑定目录
docker run -it -v /宿主机目录:/容器目录 镜像名 /bin/bash  