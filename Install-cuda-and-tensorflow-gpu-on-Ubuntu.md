## Bought a new GPU?, then let's do this for enabling `tensorflow-gpu` 

### Cleaning up before the install 

```
sudo rm /etc/apt/sources.list.d/cuda*
sudo apt remove nvidia-cuda-toolkit
sudo apt remove nvidia-*
sudo apt update
```

