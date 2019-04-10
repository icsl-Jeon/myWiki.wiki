# Getting started 
## Installation 
### (1) nvidia driver

Do not install it from its website. Dirty and success is not guaranteed
Instead, use run file as did [here](http://www.linuxandubuntu.com/home/how-to-install-latest-nvidia-drivers-in-linux)

Check whether the installation is successful with the command 

```
nvidia-smi
```

### (2) Cuda 

Visit the official site and download deb file 

If another version is required, 
```
sudo apt-get --purge remove 'cuda*'
sudo apt-get autoremove --purge 'cuda*'
```
