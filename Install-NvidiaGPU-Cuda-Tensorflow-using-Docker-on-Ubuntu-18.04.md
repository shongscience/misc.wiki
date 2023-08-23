## 0. Cleaning up before the installation 

```
sudo rm /etc/apt/sources.list.d/cuda*
sudo apt remove nvidia-cuda-toolkit
sudo apt remove nvidia-*
sudo apt update
```

## 1. Install `nvidia-smi`

First, we need `nvidia-smi` by installing an nvidia-driver. 

Follow this, 
> [1] Download a driver package from [Nvidia Repository](https://developer.nvidia.com/cuda-downloads?target_os=Linux)\
> [2] Make the downloaded package executable, \
> `sudo chmod +x cuda_10.1.105_418.39_linux.run`  
> [3] Extract the package to a couple of pieces, \
> `./cuda_10.1.105_418.39_linux.run --extract=/home/shong/Downloads` \
> [4] Install the driver first, `sudo ./NVIDIA-Linux-x86_64-418.39.run -–no-x-check` \
> [5] Restart and Check the driver, `nivida-smi`

#### Misc. 


Let's enable `vncserver` to allow vnc access 
See [this link](https://www.teknotut.com/en/install-vnc-server-with-gnome-display-on-ubuntu-18-04/)

## 2. Install `docker` and `nvidia-docker`

I followed [this korean blog](https://eungbean.github.io/2018/11/09/Ubuntu-Installation2-3/) for this docker installation. 
But, for `nvidia-docker`, do not follow this blog, since it is outdated. 

### 2.1 Install `docker`

Follow this, 
```
#Update the apt package index:
sudo apt-get update

#Install packages to allow apt to use a repository over HTTPS:
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    software-properties-common

#Add Docker’s official GPG key:
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

#Verify that you now have the key with the fingerprint:
#9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88
sudo apt-key fingerprint 0EBFCD88

#set up the stable repository
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"

#Update the apt package index:
sudo apt-get update

#Install the latest version of Docker CE
sudo apt-get install docker-ce

#Verify that Docker CE is installed correctly by running the hello-world image.
sudo docker run hello-world
```

If you want to skip typing `sudo` for `docker` commands, 
```
sudo usermod -aG docker $USER # for the current user
sudo usermod -aG docker your-user # for *your-user* 
```

### 2.2 Install `nvidia-docker`
Follow [this official nvidia-docker website](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#docker), because nvidia has used NIVIDA Container Toolkit, not nvidia-runtime, since the docker version 19.x.   


```
# If you have nvidia-docker 1.0 installed: we need to remove it and all existing GPU containers
docker volume ls -q -f driver=nvidia-docker | xargs -r -I{} -n1 docker ps -q -a -f volume={} | xargs -r docker rm -f

sudo apt-get purge -y nvidia-docker

# Setup the stable repository and the GPG key:
distribution=$(. /etc/os-release;echo $ID$VERSION_ID) \
   && curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add - \
   && curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | \
sudo tee /etc/apt/sources.list.d/nvidia-docker.list

# Install the nvidia-docker2 package (and dependencies) after updating the package listing:
sudo apt-get update
sudo apt-get install -y nvidia-docker2

# Restart the Docker daemon to complete the installation after setting the default runtime:
sudo systemctl restart docker

# Test nvidia-smi with a base CUDA container:
sudo docker run --rm --gpus all nvidia/cuda:11.0-base nvidia-smi
```


### 2.2 Install `tensorflow-docker`
Follow [this tensorflow-docker webpage](https://www.tensorflow.org/install/docker). 

Caution : 
"Take note of your Docker version with docker -v. Versions earlier than 19.03 require nvidia-docker2 and the --runtime=nvidia flag. On versions including and after 19.03, you will use the nvidia-container-toolkit package and the --gpus all flag. Both options are documented on the page linked above."

```
#docker pull
#sudo docker pull tensorflow/tensorflow[:tag] [command]
docker pull tensorflow/tensorflow                     # latest stable release
docker pull tensorflow/tensorflow:devel-gpu           # nightly dev release w/ GPU support
docker pull tensorflow/tensorflow:latest-gpu-jupyter  # latest release w/ GPU support and Jupyter

#설치 확인
docker run -it --rm --gpus all tensorflow/tensorflow:latest-gpu \
   python -c "import tensorflow as tf; print(tf.reduce_sum(tf.random.normal([1000, 1000])))"

##docker 실행
#docker run [-it] [--rm] [-p hostPort:containerPort] tensorflow/tensorflow[:tag] [command]
sudo docker run -it -gpu all -p 8888:8888 -p 6006:6006 -h tensorflow --name tensorflow tensorflow/tensorflow:latest-devel-gpu-py3
##[-it]: interactive와 pseudo-tty로 bash shell을 사용하는 옵션
##[--p]: <local port>:<container>의 포트를 연결시켜주는 옵션
##[--h]: host 이름
##[--name]: container 이름
##[--v]: container의 local저장소를 연결해주는 옵션. -v <local volume>:<container volume>

###### One possible docker command for Jupyter Notebook 
#jupyer가 지원되는 이미지 불러오기
docker pull ufoym/deepo:all-py36-jupyter

#폴더만들기
mkdir /docker/data

#이미지 실행하기
docker run -it --gpus all \
-p 8888:8888 \
-p 6006:6006 \
-h tf2j \
--name tf2j \
-v ~/docker:/data \
--ipc=host ufoym/deepo:all-py36-jupyter \
jupyter notebook --no-browser \
--ip=0.0.0.0 \
--allow-root \
--NotebookApp.token= --notebook-dir='/data'

# Some more commands options
docker run -it -p 8888:8888 -h tfgpu --name tfgpu --rm tensorflow/tensorflow:latest-gpu-jupyter jupyter notebook --no-browser --ip=0.0.0.0 --allow-root
```

Some useful shell script for `docker run`:
```
shong@slave1:~/mybin$ ls
old-runtfdocker.sh  runtfdocker.sh  shelltfdocker.sh
shong@slave1:~/mybin$ cat old-runtfdocker.sh 
#!/bin/bash
docker run -it -p 8888:8888 -h tfgpu --name tfgpu -v ~/work:/mnt --gpus all  tensorflow/tensorflow:latest-gpu-jupyter
shong@slave1:~/mybin$ cat runtfdocker.sh 
#!/bin/bash
docker run -it -p 8888:8888 -h tfgpu --name tfgpu -v ~/work:/mnt --gpus all  mytfgpu/jupyter:1.0
shong@slave1:~/mybin$ cat shelltfdocker.sh 
#!/bin/bash
docker exec -it tfgpu bash
```
From my laptop (or, any terminal computer), make a port-forward from `localhost:8888` to the Jupyter server in `slave1` as 

`alias portdocker='ssh -N -L 8888:localhost:8888 shong@slave1'`

Then, from my laptop browser, go to `localhost:8888` for jupyternotebook. 

### 3. How to Use 

a. Go to `docker` working directory

```
shong@slave1:~/work/docker$ pwd
/home/shong/work/docker
shong@slave1:~/work/docker$ ls
cnn  dummy.txt  dummy2.txt  pointnet
```
Run this if you do not type `sudo docker`
```
shong@slave1:~/work/docker$ alias |grep sudodocker
alias sudodocker='sudo usermod -aG docker $USER'
```

b. Check the docker images and containers 

```
shong@slave1:~/work/docker$ docker images
REPOSITORY              TAG                  IMAGE ID       CREATED       SIZE
mytfgpu/jupyter         1.0                  3b29e8ba3e47   2 years ago   8.76GB
tensorflow/tensorflow   latest-gpu-jupyter   346d69d2c7f8   2 years ago   5.91GB
hello-world             latest               d1165f221234   2 years ago   13.3kB
nvidia/cuda             11.0-base            2ec708416bb8   3 years ago   122MB
shong@slave1:~/work/docker$ docker container ls
CONTAINER ID   IMAGE                 COMMAND                  CREATED         STATUS         PORTS                                       NAMES
4caca2ad34ee   mytfgpu/jupyter:1.0   "bash -c 'source /et…"   8 minutes ago   Up 8 minutes   0.0.0.0:8888->8888/tcp, :::8888->8888/tcp   tfgpu
```
If there are running containers, clean them if necessary. 

c. Run the tensorflow docker 

```
shong@slave1:~/work/docker$ runtfdocker.sh 
jupyter_http_over_ws extension initialized. Listening on /http_over_websocket
[I 05:46:21.488 NotebookApp] Serving notebooks from local directory: /tf
[I 05:46:21.488 NotebookApp] Jupyter Notebook 6.3.0 is running at:
[I 05:46:21.488 NotebookApp] http://tfgpu:8888/
[I 05:46:21.488 NotebookApp] Use Control-C to stop this server and shut down all kernels (twice to skip confirmation).
```

d. Run the shell for the running docker image, if necessary
```
shong@slave1:~/work/docker$ shelltfdocker.sh 

________                               _______________                
___  __/__________________________________  ____/__  /________      __
__  /  _  _ \_  __ \_  ___/  __ \_  ___/_  /_   __  /_  __ \_ | /| / /
_  /   /  __/  / / /(__  )/ /_/ /  /   _  __/   _  / / /_/ /_ |/ |/ / 
/_/    \___//_/ /_//____/ \____//_/    /_/      /_/  \____/____/|__/


WARNING: You are running this container as root, which can cause new files in
mounted volumes to be created as the root user on your host machine.

To avoid this, run the container by specifying your user's userid:

$ docker run -u $(id -u):$(id -g) args...

root@tfgpu:/tf# 
root@tfgpu:/tf# 
root@tfgpu:/tf# pwd
/tf
root@tfgpu:/tf# 
```

e. Commit any changes to the running docker image, if any changes should be updated. 
```
shong@slave1:~/work/docker$ docker commit -a "shong" -m "mytfgpu" tfgpu mytfgpu/jupyter:1.0
sha256:e20614697fe6c831bb53039f8b8f7f0711c370cfd96df828191b90aa3bd6b659
```


### 4. Useful Docker Commands 

* Committing the container `tfgpu` to an image `mytfgpu/jupyter:1.0` with author `-a "shong"` and message `-m "mytfgpu"` 
```
$ docker commit -a "shong" -m "mytfgpu" tfgpu mytfgpu/jupyter:1.0
```
then, a new image will be created as 
```
shong@slave1:~$ docker images
REPOSITORY              TAG                  IMAGE ID       CREATED              SIZE
mytfgpu/jupyter         1.0                  e306e938a24f   About a minute ago   8.76GB
tensorflow/tensorflow   latest-gpu-jupyter   346d69d2c7f8   2 months ago         5.91GB
hello-world             latest               d1165f221234   5 months ago         13.3kB
nvidia/cuda             11.0-base            2ec708416bb8   11 months ago        122MB
```
* Useful `alias`

```
alias cleancon='sudo docker container rm -f $(docker ps -aq)'
alias sudodocker='sudo usermod -aG docker $USER'
```