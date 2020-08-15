[Gear Building Tutorial](https://docs.flywheel.io/hc/en-us/articles/360041766774-Gear-Building-Tutorial) 参照官方指南
## 一，Environment Setup 设置开发环境
### 1.Docker 安装虚拟环境
  * Ubuntu Focal 20.04(LTS)
```bash
sudo apt-get remove docker docker-engine docker.io containerd runc
sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates curl gnupg-agen software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo apt-key fingerprint 0EBFCD88
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
apt-cache madison docker-ce
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker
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

# Building A Matlab Gear
[Background](https://docs.flywheel.io/hc/en-us/articles/360019040653-Building-A-Matlab-Gear)

[Matlab Compiler Runtime](https://www.mathworks.com/products/compiler/matlab-runtime.html)

## Example Matlab Gears
[Gannet](https://github.com/scitran-apps/gannet): Build context for a Gear that can run Gannet. Gannet is a software package designed for the analysis of edited magnetic resonance spectroscopy (MRS) data. 

## Matlab Code
```bash
mcc -m run_ACR_test.m -o autoQA
rm mccExcludedFiles.log readme.txt requiredMCRProducts.txt run_autoQA.sh 
./autoQA
docker run --rm -ti \
    -v </path/to/MSAE/parent/folder>:/execute \
    flywheel/matlab-mcr:v97 \
    /execute/autoQA [<any input arguments>]
```

## Available MCR images via Flywheel Dockerhub
```bash
docker pull flywheel/matlab-mcr:v97
docker build --no-cache -t ahsoka/matlab-mcr:0.1.0 .
docker image ls
docker container run -it --rm <IMAGE ID> /bin/bash
docker container ls --all
docker container rm <IMAGE ID>
fw gear local
fw gear upload
```
