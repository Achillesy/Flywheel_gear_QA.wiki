## Step 1. build docker image
```bash
docker pull flywheel/matlab-mcr:v97
docker build --no-cache -t ahsoka/matlab-mcr:0.1.0 .
docker image ls
docker container run -it --rm <IMAGE ID> /bin/bash
docker container ls --all
docker container rm <IMAGE ID>
```
## Step 2. build matlab code
```bash
bash mccMake.sh
./autoQA
```
## Step 3. debug at local
```bash
cd /flywheel/v0
bash prerun.sh
```
## Step 4. debug in image
```bash
cd /flywheel/v0
bash testImage.sh
./run
```
in docker container
```bash
cp -R /execute/. /flywheel/v0
cd /flywheel/v0
./run
```

## Step 5. upload
```bash
fw gear local
fw gear upload
docker image ls
docker image rm <IMAGE ID>
```
