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



## 2. Install `nvidia-smi`

"Software & Updates" > "Additional Drivers" > 

The below seems obsolete.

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

I followed [this korean blog](https://eungbean.github.io/2018/11/09/Ubuntu-Installation2-3/) for this docker installation. 
But, for `nvidia-docker`, do not follow this blog, since it is outdated. 

### 3.1 Install `docker`

Follow this, 