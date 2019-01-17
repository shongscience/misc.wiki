## Bought a new GPU?, then let's do this for enabling `tensorflow-gpu` 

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

### Optional: install Nvidia driver manually
I prefer this for many reasons, not using `apt-get install` 
```
sudo sh ./NVIDIAxxxx.run --no-x-check
```
To uninstall this driver, 
```
sudo sh ./NVIDIAxxxx.run --uninstall
```

### Install cuda-toolkit
```
sudo apt-get install nvidia-cuda-toolkit
```


