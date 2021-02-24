[Gear Building Tutorial](https://docs.flywheel.io/hc/en-us/articles/360041766774-Gear-Building-Tutorial) 参照官方指南
## 一，Environment Setup 设置开发环境
### 1.Docker 安装虚拟环境
  * Ubuntu Focal 20.04(LTS)

https://docs.docker.com/engine/install/ubuntu/
```bash
# SET UP THE REPOSITORY
# 1.Update the apt package index and install packages to allow apt to use a repository over HTTPS:
sudo apt-get remove docker docker-engine docker.io containerd runc
sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common

# 2.Add Docker’s official GPG key:
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo apt-key fingerprint 0EBFCD88

# 3.Use the following command to set up the stable repository.
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

# INSTALL DOCKER ENGINE
# 1.Update the apt package index, and install the latest version of Docker Engine and container.
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
# 2.List the versions available in your repo:
apt-cache madison docker-ce
```

https://docs.docker.com/engine/install/linux-postinstall/
```bash
# Post-installation steps for Linux
# 1.Create the docker group.
sudo groupadd docker
# 2.Add your user to the docker group.
sudo usermod -aG docker $USER
# 3.Log out and log back in so that your group membership is re-evaluated.
newgrp docker
# 4.Verify that you can run docker commands without sudo.
docker version
docker login
docker run hello-world
sudo systemctl status docker
docker logout
```
### 2.Flywheel Command-Line Interface 安装fw命令行
```bash
cd ~/Downloads/linux_amd64/
sudo mv ./fw /usr/local/bin
fw login <yourapikey>
fw logout
```
### 3.Flywheel SDK 安装flywheel-sdk
```bash
sudo apt-get install python3-pip
python3 -m pip install flywheel-sdk
```

## 二，"Hello World" 简单开发步骤
We'll develop this example gear in the following steps:
1. Develop a working **run script**
2. Generate a **Manifest**
3. Generate a **Dockerfile**
4. Test the gear locally
5. Upload to Flywheel


## 三，The Flywheel Environment 虚拟机下的目录结构
```
/flywheel/v0/
     ├── input/
     ├── output/
     └── config.json
```

## 四，The Run Script 运行脚本

## 五，The Manifest 配置单

## 六，The Dockerfile 创建虚拟机
```bash
docker pull alpine:latest
docker image ls
docker image rm <IMAGE_ID> -f
docker build -t ahsoka/alpine-python:0.1.0 .
docker push ahsoka/alpine-python:0.1.0
```

## 七，Testing/Debugging 调试
```bash
fw gear local --my_name="Ahsoka Tano" --message_file=message.txt --num_rep=3
fw gear upload
```
