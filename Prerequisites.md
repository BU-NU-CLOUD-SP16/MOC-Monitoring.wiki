Note that currently (March 2016), all monasca systems only work on Ubuntu machines.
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