## CUDA 12.3 and PyTorch on Ubuntu 22.04

## [0] Basic Setup

* To see the ubuntu's kernel version, `$ uname -r`

* Install useful packages,
```
sudo apt update
sudo apt install vim
sudo apt install git
sudo apt install build-essential
```

Check the gcc version, `gcc --version` 

#### [0-1]. Cleaning up before the installation 

```
sudo rm /etc/apt/sources.list.d/cuda*
sudo apt remove nvidia-cuda-toolkit
sudo apt remove nvidia-*
sudo apt update
```
#### (optional) Install `sshd` and set passwordless access

Ok, `sshd` is optional in ubuntu. Install and launch it. 

```bash
$ sudo apt install openssh-server
$ service ssh restart
$ service ssh status
```

And, do a setup for passwordless localhost access 
```bash
$ ssh-keygen -t rsa 
> then, 'enter' for all questions
$ cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
$ chmod og-wx ~/.ssh/authorized_keys
$ ssh localhost
```
This password-less `localhost` access is require for `local` hadoop mode.  
**For cluster mode**, put the pub key to the master and slaves for password-less accesses to each other 
```bash
$ ssh-copy-id -i $HOME/.ssh/id_rsa.pub shong@spark00
$ ssh-copy-id -i $HOME/.ssh/id_rsa.pub shong@spark01
$ ssh-copy-id -i $HOME/.ssh/id_rsa.pub shong@spark02
...
```

Add `master`,`slave1`,`slave2` to `/etc/hosts` 
and edit `/etc/hostname` for changing the node name if necessary 

```
shong@spark00:~$ cat /etc/hosts
127.0.0.1	localhost

# Spark cluster master and slaves
192.168.0.1     spark00
192.168.0.101   spark01
192.168.0.102   spark02
192.168.0.103   spark03
192.168.0.104   spark04
192.168.0.105   spark05
192.168.0.106   spark06
192.168.0.107   spark07
192.168.0.108   spark08
192.168.0.109   spark09

# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```


#### Misc. 
* If you have some errors in your scala interpreter, you may need this in your `.bashrc` :
```
export TERM=xterm-color
```

#### [0-2]. Install `nvidia-smi`

First, we need `nvidia-smi` by installing an nvidia-driver. 

Follow this, 
> [1] Download a driver package from [Nvidia Repository](https://developer.nvidia.com/cuda-downloads?target_os=Linux)\
> [2] Make the downloaded package executable, \
> `sudo chmod +x cuda_10.1.105_418.39_linux.run` \  
> `sudo mkdir /home/shong/Downloads/nvidia` \
> [3] Extract the package to a couple of pieces, \
> `./cuda_10.1.105_418.39_linux.run --extract=/home/shong/Downloads/nvidia` \
> `cd ./nvidia`\
> [4] Install the driver first, `sudo ./NVIDIA-Linux-x86_64-418.39.run -–no-x-check` \
> if you are using Nouveau, the nvidia-installer will disable it for you in the installation menu \
> [5] Restart and Check the driver, `nivida-smi` and `nvidia-smi -L` 


#### [0-3] Install `docker`

I consulted [this korean blog](https://better-tomorrow.tistory.com/entry/%EB%8F%84%EC%BB%A4-%EC%84%A4%EC%B9%98-%EB%B0%8F-Tensorflow-gpu-%EC%84%B8%ED%8C%85) for this docker installation. 

Follow this, 


```
#from https://gist.github.com/nathzi1505/d2aab27ff93a3a9d82dada1336c45041

sudo apt-get update
sudo apt-get remove docker docker-engine docker.io
sudo apt install docker.io
sudo systemctl start docker
sudo systemctl enable docker
docker --version

sudo usermod -a -G docker $USER
newgrp docker

sudo apt install curl
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list

sudo apt-get update && sudo apt-get install -y nvidia-container-toolkit
sudo systemctl restart docker
```

* to see the group users `getent group docker`

* For a quick test of docker installation, <br />
`docker run hello-world` 

* Since `nvidia/cuda:latest` is obsolete now, pull a [specific image](https://hub.docker.com/r/nvidia/cuda) as below <br /> 
`docker pull nvidia/cuda:12.3.1-base-ubuntu22.04` 



## [1] trying a docker image 

- No official docker yet for CUDA 12.3 
- User-made docker is here: [https://hub.docker.com/r/fabricsoul/pytorch-jupyter-cuda](https://hub.docker.com/r/fabricsoul/pytorch-jupyter-cuda)

## [2] Some shell commands
```
bash_prompt$ cat latest-ptdocker.sh 
#!/bin/bash
docker run -it -p 8888:8888 -h ptgpu --name ptgpu -v /home/shong/work/dockerworkdir:/app --gpus all fabricsoul/pytorch-jupyter-cuda:latest 
```

```
bash_prompt$ cat shellptdocker.sh 
#!/bin/bash
docker exec -it ptgpu bash
```


## [3] commit changes 

- set jupyter lab password
```
bash$ jupyter lab password
```
or, use editing `jupyter_server_conf.json` as explain the [4] section. 
- install some pip packages : 
```
pip install numpy scipy pandas astropy healpy pyarrow scikit-learn
```

- then, commit the image for saving the updates 
```
bash$ docker commit -a "shong" -m "myptgpu" ptgpu myptgpu/cuda-jupyterlab:1.0
```

- Some basic docker commands
```
$ docker images 
$ docker container ls
$ sudo docker rm $(docker ps -a -q)
```


## [4] Special Issue: Jupyter Lab Password Auth 

Jupyter Server 2.0 uses different **token** and **password** system. 

So you should not pass the token or password like this:
```
docker run --gpus all -it -p 8888:8888 \
  -v /path/to/your/app:/app \
  -e JUPYTER_TOKEN=your_token \
  -e JUPYTER_PASSWORD=your_password \
  my_cuda_jupyter_image
```
This is not working now.. 

#### You should follow the below:
- run like this without `-e` environment options: 
```
bash$ cat myptdocker.sh 
#!/bin/bash
docker run -it -p 8888:8888 -h ptgpu --name ptgpu \
       	-v /home/shong/work/dockerworkdir:/app --gpus all myptgpu/cuda-jupyterlab:1.0
```
- then, open container shell: 
```
bash$ cat shellptdocker.sh 
#!/bin/bash
docker exec -it ptgpu bash
```
- find and open `jupyter_server_conf.json` 
```
root@ptgpu:~/.jupyter# ls
jupyter_server_config.json

root@ptgpu:~/.jupyter# cat jupyter_server_config.json 
{
  "PasswordIdentityProvider": {
    "hashed_password": "sha1:randomcrazynumber"
  }
}

```

- to get the hashed password: 
```
from notebook.auth import passwd
hashed_password = passwd("anypwyouwant")
print(hashed_password)
```

### [5] Adding `xgboost` and `lightgbm` to myptgpu/cuda-jupyterlab 1.5 

- Now, I need to install `xgboost`  for comparing them with TabNet. 
This will be a new docker image version 1.5 

```
shong@spark10:~/work$ docker commit -a "shong" -m "myptgpu" ptgpu myptgpu/cuda-jupyterlab:1.5
sha256:d537656651ac148505ebfb1b56ebee2fe65ec96f4980f695e4736538055af790
shong@spark10:~/work$ docker images
REPOSITORY                TAG                       IMAGE ID       CREATED         SIZE
myptgpu/cuda-jupyterlab   1.5                       d537656651ac   9 seconds ago   12.7GB
myptgpu/cuda-jupyterlab   1.0                       c24bc8d3e10a   2 days ago      12.3GB
tensorflow/tensorflow     latest-gpu-jupyter        24ed47f2df9c   4 months ago    7.69GB
nvidia/cuda               12.3.1-base-ubuntu22.04   bcdbb14063fa   7 months ago    243MB
hello-world               latest                    d2c94e258dcb   14 months ago   13.3kB
```

- This new 1.5 version also has all dependent packages for `IGNNet`!

- Working on `NODE` implementation too. This will be version 2.0


### [6] transfer a docker image from `spark10` to `slave1` 

- save the docker image to a local file at `spark10`

```
shong@spark10:~/work/images-docker$ docker images
REPOSITORY                TAG                       IMAGE ID       CREATED         SIZE
myptgpu/cuda-jupyterlab   2.0                       8e55e5fb708b   11 days ago     12.7GB
myptgpu/cuda-jupyterlab   1.5                       d537656651ac   2 weeks ago     12.7GB
myptgpu/cuda-jupyterlab   1.0                       c24bc8d3e10a   3 weeks ago     12.3GB
tensorflow/tensorflow     latest-gpu-jupyter        24ed47f2df9c   5 months ago    7.69GB
nvidia/cuda               12.3.1-base-ubuntu22.04   bcdbb14063fa   8 months ago    243MB
hello-world               latest                    d2c94e258dcb   15 months ago   13.3kB
shong@spark10:~/work/images-docker$ docker save -o myptgpu-cuda-jupyterlab-2.0.tar myptgpu/cuda-jupyterlab:2.0
shong@spark10:~/work/images-docker$ ls
myptgpu-cuda-jupyterlab-2.0.tar
```
- copy and load the docker image at `slave1`

```
shong@spark10:~/work/images-docker$ scp ./myptgpu-cuda-jupyterlab-2.0.tar shong@slave1:/home/shong/work/images-docker
```

- load the docker image at `slave1` 
```
docker load -i /path/to/destination/cuda-jupyterlab_2.0.tar
```