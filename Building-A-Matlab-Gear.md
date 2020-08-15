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
