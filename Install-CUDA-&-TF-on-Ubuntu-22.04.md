## 0. Basic Packages

* To see the ubuntu's kernel version, `$ uname -r`

* Install useful packages,
```
sudo apt update
sudo apt install vim
sudo apt install git
sudo apt install build-essential
```

Check the gcc version, `gcc --version` 

## 1. Cleaning up before the installation 

```
sudo rm /etc/apt/sources.list.d/cuda*
sudo apt remove nvidia-cuda-toolkit
sudo apt remove nvidia-*
sudo apt update
```
### (optional) Install `sshd` and set passwordless access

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


### Misc. 
* If you have some errors in your scala interpreter, you may need this in your `.bashrc` :
```
export TERM=xterm-color
```

* Before installing `filezilla`, install `openssh-server` first due to some dependency issue, 
```
sudo apt install filezilla
```


## 2. Install `nvidia-smi`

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


## 3. Install `docker` and `tensorflow-docker`

I followed [this korean blog](https://better-tomorrow.tistory.com/entry/%EB%8F%84%EC%BB%A4-%EC%84%A4%EC%B9%98-%EB%B0%8F-Tensorflow-gpu-%EC%84%B8%ED%8C%85) for this docker installation. 

### 3.1 Install `docker`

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

* For a quick test of docker installation, <br />
`docker run hello-world` 

* Since `nvidia/cuda:latest` is obsolete now, pull a [specific image](https://hub.docker.com/r/nvidia/cuda) as below <br /> 
`docker pull nvidia/cuda:12.3.1-base-ubuntu22.04` 

### 3.2 Pull `tensorflow` docker image

```
docker pull tensorflow/tensorflow:latest-gpu-jupyter
```

* show what I have got, 
```
shong@spark10:~/work$ docker images
REPOSITORY              TAG                       IMAGE ID       CREATED        SIZE
tensorflow/tensorflow   latest-gpu-jupyter        a2cf87758fef   4 weeks ago    7.32GB
nvidia/cuda             12.3.1-base-ubuntu22.04   bcdbb14063fa   4 weeks ago    243MB
hello-world             latest                    d2c94e258dcb   8 months ago   13.3kB
```

#### Useful shell command for runing docker 

```
shong@spark10:~/mybin$ ls
original-runtfdocker.sh  runtfdocker.sh  shelltfdocker.sh
shong@slave1:~/mybin$ cat original-runtfdocker.sh 
#!/bin/bash
docker run -it -p 8888:8888 -h tfgpu --name tfgpu -v ~/work:/mnt --gpus all  tensorflow/tensorflow:latest-gpu-jupyter
shong@spark10:~/mybin$ cat runtfdocker.sh 
#!/bin/bash
docker run -it -p 8888:8888 -h tfgpu --name tfgpu -v ~/work:/mnt --gpus all  mytfgpu/jupyter:1.0
shong@spark10:~/mybin$ cat shelltfdocker.sh 
#!/bin/bash
docker exec -it tfgpu bash
```

`mytfgpu/jupyter:1.0` is a new committed version of `tensorflow/tensorflow:latest-gpu-jupyter` with 

> * adding more python packages, such as `astropy,healpy,emcee,tqdm` etc <br />
> * `$ jupyter notebook password` for password access, not token access 

- tensorflow docker images and versions information: [https://hub.docker.com/r/tensorflow/tensorflow](https://hub.docker.com/r/tensorflow/tensorflow)

### 3.3 Commit to a customized `mytfgpu/jupyter:1.0` 

Currently `tf 2.15` is not compatible with `cuda 12.3.1`; hence, trying a `nightly` version. 

```
docker pull tensorflow/tensorflow:nightly-gpu-jupyter
```

Then, 
* install useful python package such as `healpy`, `astropy`, `emcee`, `scikit-learn`,`tensorflow-addons`, and etc. 
* set a password for jupyter notebook 

```
root@tfgpu:/tf# jupyter notebook password
Enter password: 
Verify password: 
[JupyterPasswordApp] Wrote hashed password to /root/.jupyter/jupyter_server_config.json
```

Finally, commit my new customized `tfgpu` as, 

```
shong@spark10:~/work$ docker commit -a "shong" -m "mytfgpu" tfgpu mytfgpu/jupyter:1.0
sha256:5dc18d366214a5cc96424c20edb5556161a6357b8143d64f39a900b12c80c33f
shong@spark10:~/work$ docker images
REPOSITORY              TAG                       IMAGE ID       CREATED         SIZE
mytfgpu/jupyter         1.0                       5dc18d366214   7 seconds ago   8.06GB
tensorflow/tensorflow   nightly-gpu-jupyter       29e422020f02   17 hours ago    7.53GB
tensorflow/tensorflow   latest-gpu-jupyter        a2cf87758fef   4 weeks ago     7.32GB
nvidia/cuda             12.3.1-base-ubuntu22.04   bcdbb14063fa   4 weeks ago     243MB
hello-world             latest                    d2c94e258dcb   8 months ago    13.3kB
``` 

### 3.4 Multiple Port-Forwardings

Jupyter Server runs on `spark10`. 

I need to access to the jupyter server via `spark00`; hence, mylaptop -> spark00 -> spark10. 

On spark00, 
`ssh -N -L 8888:localhost:8888 shong@spark10`

On my laptop,
`ssh -N -L 8888:localhost:8888 shong@spark00 -p <accessport>`

Then, on my laptop web browser, try `http://localhost:8888`

