# Ubuntu Prerequisites
Before proceeding with any monasca-related VM, make sure apt-get is updated:
```
sudo apt-get update
```
Then install pip, python-dev, and psutil:
```
sudo apt-get install python-pip
sudo pip install --upgrade pip
sudo apt-get install python-dev
sudo pip install psutil
```

#Centos7 Prerequisites
```
sudo rpm -iUvh http://dl.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-5.noarch.rpm
```
Then install pip, python-dev, and psutil:
```
sudo yum install gcc
sudo yum -y install python-pip
sudo pip install --upgrade pip
sudo yum install python-devel
sudo pip install psutil
```