## 0. Cleaning up before the install 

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

## 2. Install `docker` 

I followed (this korean blog)[https://eungbean.github.io/2018/11/09/Ubuntu-Installation2-3/]