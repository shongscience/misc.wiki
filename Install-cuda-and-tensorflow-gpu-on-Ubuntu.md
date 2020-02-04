## Bought a new GPU?, then let's do this for enabling `tensorflow-gpu` 

> **You must check which CUDA is compatible with your TF version**. For example, TF1.13.1 needs CUDA.10.0. and cuDNN.7.4. Other CUDAs will produce compatible issues. 

Here is [the compatibility table](https://www.tensorflow.org/install/source#linux).

### Cleaning up before the install 

```
sudo rm /etc/apt/sources.list.d/cuda*
sudo apt remove nvidia-cuda-toolkit
sudo apt remove nvidia-*
sudo apt update
```

### Install the key, Add the repo, and Update the system
```
sudo apt-key adv --fetch-keys  http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64/7fa2af80.pub
```
```
sudo bash -c 'echo "deb http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64 /" > /etc/apt/sources.list.d/cuda.list'
```
```
sudo apt update
```
## Manual Installation CUDA 10.1 on Ubuntu 16.04

Since I am using RTX2070, I need to use CUDA 10.x. 

Follow [this link](https://computervisionpoints.com/2018/12/17/installation-of-nvidia-driver-and-cuda-10-0-in-ubuntu-16-04/), until installing driver and cuda. 

Then, follow [this link](https://medium.com/@cjanze/how-to-install-tensorflow-with-gpu-support-on-ubuntu-18-04-lts-with-cuda-10-nvidia-gpu-312a693744b5) for the rest including adding paths in `.bashrc` and building cuda examples. 

### Step-by-Step Instructions

#### Installing Driver

> [1] Download a driver package from [Nvidia Repository](https://developer.nvidia.com/cuda-downloads?target_os=Linux)

> [2] Make the downloaded package executable, 
```sudo chmod +x cuda_10.1.105_418.39_linux.run``` 

> [3] Extract the package to a couple of pieces, 
> `./cuda_10.1.105_418.39_linux.run --extract=/home/shong/Downloads`

> [4] Install the driver first, `sudo ./NVIDIA-Linux-x86_64-418.39.run -–no-x-check`

> [5] Restart and Check the driver, `nivida-smi`

#### Installing CUDA Tool-kits

> [6] Now run the cuda pacakge again for cuda-tool-kits, 
`sudo ./cuda_10.1.105_418.39_linux.run`. 
Accept the EULA and choose the tool-kit-install only. Ignore any warnings or errors. 

> [7] Restart and Edit bashrc, `sudo vim ~/.bashrc`, to add the below paths:
```
export PATH=/usr/local/cuda-10.1/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda-10.1/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```
> [8] Source the bashrc and Run `nvcc -V` 

> [9] Build CUDA examples, 

```
cd /home/shong/Downloads/cuda-samples
make
```

> [10] Run the deviceQuery, 

```
cd /home/shong/Downloads/cuda-samples/bin/x86_64/linux/release
./deviceQuery
```

#### Installing cuDNN

> [11] Download cuDNN at [Nvidia cuDNN Repository](https://developer.nvidia.com/cudnn). You need a nvidia developer account; the registration is simple. I used my google account. 

> [12] Download three `deb` to `~/Downloads/cudnn`

```
- cuDNN Runtime Library for Ubuntu16.04 (Deb)
- cuDNN Developer Library for Ubuntu16.04 (Deb)
- cuDNN Code Samples and User Guide for Ubuntu16.04 (Deb)
```

> [13] Manually install `deb`s 

```
$ cd ~/Downloads/cudnn
$ sudo dpkg -i libcudnn7_7.5.1.10-1+cuda10.1_amd64.deb
$ sudo dpkg -i libcudnn7-dev_7.5.1.10-1+cuda10.1_amd64.deb
$ sudo dpkg -i libcudnn7-doc_7.5.1.10-1+cuda10.1_amd64.deb
```

> [14] Test cuDNN 

```
$ cp -r /usr/src/cudnn_samples_v7/ $HOME
$ cd $HOME/cudnn_samples_v7/mnistCUDNN
$ make clean && make
$ ./mnistCUDNN
```

#### `conda` tensorflow-gpu environment

```
$ conda create -n tfgpu python=2.7 keras tensorflow-gpu pandas matplotlib jupyter nb_conda
```




### Optional: some useful tips
`--no-x-check` is sort of mandatory.  
```
sudo sh ./NVIDIAxxxx.run --no-x-check
```
To uninstall the manually installed driver, 
```
sudo sh ./NVIDIAxxxx.run --uninstall
```

To uninstall CUDA Toolkits, 
```
cd /usr/local/cuda-10.2/bin
chmod +x uninstall_cuda_10.2.pl
sudo ./uninstall_cuda_10.2.pl
```

To `pip` install in a conda environment, see [this link](https://www.anaconda.com/using-pip-in-a-conda-environment/)

## Install cuda for Ubuntu 18.04
### Step-by-Step Instructions
> [0] Prerequisites :
```
$ sudo apt-get install build-essential
$ sudo apt install openssh-server
```

```
$ sudo apt install gcc
$ sudo apt install g++
```
Or, if you need a specific version,
```
$ sudo apt install gcc-6
$ sudo apt install g++-6
$ sudo ln -s /usr/bin/gcc-6 /usr/local/cuda/bin/gcc
$ sudo ln -s /usr/bin/g++-6 /usr/local/cuda/bin/g++
```

#### Installing Driver

> [1] Download a driver package from [Nvidia Repository](https://developer.nvidia.com/cuda-downloads?target_os=Linux)

```
$ wget http://developer.download.nvidia.com/compute/cuda/10.2/Prod/local_installer/cuda_10.2.89_440.33.01_linux.run
```

> [2] Make it executable and extract driver files

```  
$ sudo chmod +x ./cuda_10.2.89_440.33.01_linux.run
$ ./cuda_10.2.89_440.33.01_linux.run --extract=/home/shong/Downloads
```

> [3] Install the driver first, `sudo ./NVIDIA-Linux-x86_64-440.33.01.run --no-x-check`

> [4] Restart and Check the driver, `nivida-smi`

#### To disable `nouveau`

> Create a `conf` file as:
```
$ sudo nano /etc/modprobe.d/blacklist-nouveau.conf
```
> Add these lines:
```
blacklist nouveau
options nouveau modeset=0
```
```
$ sudo update-initramfs -u
```
> then, reboot

#### Installing CUDA Toolkits

> [6] Now run the cuda pacakge again for cuda-tool-kits, 
`sudo ./cuda_10.2.89_440.33.01_linux.run`. 
Accept the EULA and choose the tool-kit-install only. Ignore any warnings or errors. 

> [7] Restart and Edit bashrc, `sudo vim ~/.bashrc`, to add the below paths:
```
export PATH=/usr/local/cuda-10.2/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda-10.2/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```
> [8] Source the bashrc and Run `nvcc -V` 

> [9] Build CUDA examples, 

```
cd /home/shong/Downloads/cuda-samples
make -k
```

> [10] Run the deviceQuery, 

```
cd /home/shong/Downloads/cuda-samples/bin/x86_64/linux/release
./deviceQuery
```
#### Installing cuDNN

> [11] Download cuDNN at [Nvidia cuDNN Repository](https://developer.nvidia.com/cudnn). You need a nvidia developer account; the registration is simple. I used my google account, prolle..  

> [12] Download three `deb` to `~/Downloads/cudnn`

```
- cuDNN Runtime Library for Ubuntu18.04 (Deb)
- cuDNN Developer Library for Ubuntu18.04 (Deb)
- cuDNN Code Samples and User Guide for Ubuntu18.04 (Deb)
```

> [13] Manually install `deb`s 

```
$ cd ~/Downloads/cudnn
$ sudo dpkg -i libcudnn7_7.6.5.32-1+cuda10.2_amd64.deb
$ sudo dpkg -i libcudnn7-dev_7.6.5.32-1+cuda10.2_amd64.deb
$ sudo dpkg -i libcudnn7-doc_7.6.5.32-1+cuda10.2_amd64.deb
```

> [14] Test cuDNN 

```
$ cp -r /usr/src/cudnn_samples_v7/ $HOME
$ cd $HOME/cudnn_samples_v7/mnistCUDNN
$ make clean && make
$ ./mnistCUDNN
```
#### Install anaconda 

Download anaconda from [https://repo.continuum.io/archive/](https://repo.continuum.io/archive/)

```bash
$ cd ~/Downloads
$ bash Anaconda2-5.1.0-Linux-x86_64.sh -b -p ~/anaconda2
```