# Why `hdf5` is so tricky for python users 

In the neutral area for all data handlers, `csv`, `csv.gz`, `json`, `xml` are common formats. 

But there are two forces of extremists using different techs and philosophy [1] c fortran based users, and [2] java or python users. 

## `hdf5` is bad for python users, and hellish for big data users 

`pyarrow` and `pandas` seem to abandon the support for `hdf5`. 
Hence, the only way to read `hdf5` in python shell is to use `h5py`. 

It is not bad, but the read python objects are hellish for big data users, due to its lack of distributed parallelish feature. 


## My solution is ... 

[1] read `hdf5` using `h5py` package
[2] directly create a Spark DataFrame from the `h5py` objects, since Spark DataFrame is `lazy` via `on-demand-triggering` DAG scheduler. 

So.. from the local storage on master node, read hdf5 files, then save them using Spark DataFrame to cluster-wise hadoop file system. 

I guess this is the only way to handle large hdf5 files at big data scale. 