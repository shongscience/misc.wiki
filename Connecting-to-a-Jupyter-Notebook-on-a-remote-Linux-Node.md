## How it works 

### On the remote Linux Node 

Launch a Jupyter Notebook without browser: 

> ```shong@slave4:~$ jupyter notebook --no-browser --port=9999```

### On the local 

```SSH``` to the remote Linux Node as, 

>```ssh -N -L localhost:9998:localhost:9999 shong@slave4``` 

Then, launch a browser and connect to the remote Jupyter Notebook through ```localhost:9998``` port

 
