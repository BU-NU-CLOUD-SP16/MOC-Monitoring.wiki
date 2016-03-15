## Requirements

Monasca-Common is required to install Monasca Persister. Make sure you have installed monasca-common before doing the following process.
Also install all the requirements provided in requirements.txt

## Set up

1. Clone the github repo from OpenStack/monasca-persister
    
    ```
git clone https://github.com/openstack/monasca-persister.git
```

2. Set up python modules
 
    ```
cd monasca-persister
python setup.py install
```

## Configuration

   Modify persister.conf in monasca-persister/monasca-persister accordingly.

## Run Persister

In the monasca-persister/monasca-persister directory, run the following command:

```
sudo python persister.py --config-file persister.conf
```
If you would like to run it in background, do:
```
sudo nohup python persister.py --config-file persister.conf &
```

###NOTE

There is a dependency, kafka-python library, that need to be installed in a version less than 1.0. 
We installed version 0.9.5