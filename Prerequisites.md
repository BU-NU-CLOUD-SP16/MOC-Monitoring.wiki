Note that currently (March 2016), all monasca systems only work on Ubuntu machines.
Before proceeding with any monasca-related VM, make sure apt-get is updated:
```
sudo apt-get update
```
Then install pip and python-dev:
```
sudo apt-get install python-pip
sudo pip install --upgrade pip
sudo pip install psutil

sudo apt-get install python-dev
```
And install Java environment:
```
sudo apt-get install default-jre
sudo apt-get install default-jdk
```