## CUDA 12.3 and PyTorch on Ubuntu 22.04

### [1] trying a docker image 

- No official docker yet for CUDA 12.3 
- User-made docker is here: [https://hub.docker.com/r/fabricsoul/pytorch-jupyter-cuda](https://hub.docker.com/r/fabricsoul/pytorch-jupyter-cuda)

### [2] Some shell commands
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


### [3] commit changes 

- set jupyter lab password 
```
bash$ jupyter lab password
```
- install some pip packages 
- then, commit the image for saving the updates 
```
bash$ docker commit -a "shong" -m "myptgpu" ptgpu myptgpu/cuda-jupyterlab:1.0
```

### [4] Special Issue: Jupyter Lab Password Auth 

Jupyter Server 2.0 uses different **token** and **password** system. 

So you should not pass the token or password like this:




