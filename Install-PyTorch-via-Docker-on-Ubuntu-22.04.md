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


### [4] Special Issue: Jupyter Lab Password Auth 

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

Now, I need to install `xgboost` (or `lightgbm`) for comparing them with TabNet. 

This will be a new docker image version 1.5





