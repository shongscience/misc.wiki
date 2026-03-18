# Ubuntu System Management

## Basic jobs 

### 1. Create Users
```bash
sudo adduser yksheen
sudo adduser kthongkham
```

### 2. Add Required Groups (match existing user template: hippo)
```bash
sudo usermod -aG users,docker yksheen
sudo usermod -aG users,docker kthongkham
```

Users must be in the docker group to run Docker containers.

### 3. Set Home Directory Permissions
```bash
sudo chmod 750 /home/yksheen
sudo chmod 750 /home/kthongkham
```

### 4. Create Data Directories
```bash
sudo mkdir -p /data1/yksheen /data2/yksheen /data3/yksheen /data4/yksheen
sudo mkdir -p /data1/kthongkham /data2/kthongkham /data3/kthongkham /data4/kthongkham
```

### 5. Set Ownership
```bash
sudo chown -R yksheen:yksheen /data1/yksheen /data2/yksheen /data3/yksheen /data4/yksheen
sudo chown -R kthongkham:kthongkham /data1/kthongkham /data2/kthongkham /data3/kthongkham /data4/kthongkham
```


### 6. Set Directory Permissions (private access)
```bash
sudo chmod 700 /data1/yksheen /data2/yksheen /data3/yksheen /data4/yksheen
sudo chmod 700 /data1/kthongkham /data2/kthongkham /data3/kthongkham /data4/kthongkham
```

Each user has exclusive access to their own data directories.

### 7. Verify Docker Access
```bash
su - yksheen
docker ps
```

If permission is denied:

```bash
newgrp docker
```

or re-login.

Notes

This setup follows the existing user template (hippo).

- /home is for code and documents.

- /data1, /data2 are for active datasets.

- /data3, /data4 are recommended for backups.

- Users must regularly back up important data.
