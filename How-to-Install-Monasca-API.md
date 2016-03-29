* [Monasca API github repository](https://github.com/openstack/monasca-api)

#Requirements

1. Install [prerequisites] (https://github.com/BU-NU-CLOUD-SP16/MOC-Monitoring/wiki/Prerequisites)
2. **Kafka** (The instructions for installing found [here](https://github.com/BU-NU-CLOUD-SP16/MOC-Monitoring/wiki/How-to-Install-Kafka-MQ)).
3. **InfluxDB** (The instructions for installing found [here](https://github.com/BU-NU-CLOUD-SP16/MOC-Monitoring/wiki/How-to-Install-InfluxDB)).
4. Install Git with command `sudo apt-get install git`
5. Install Java environment with command `sudo apt-get install default-jre` & `sudo apt-get install default-jdk`
5. Install Java maven with command `sudo apt-get install maven`
6. Requires **monasca-common** from [here](https://github.com/openstack/monasca-common). First git clone this repository and do mvn install.
```
git clone https://github.com/stackforge/monasca-common.git
cd monasca-common
mvn clean install
```
To install the python monasca-common modules run the following command:
```
cd monasca-common
sudo python setup.py install
```

# Installation
monasca-api is a RESTful API server implemented in both Python and Java. Here we explain installation of python version.
To install the python api implementation, git clone the source and run the following command:

```
git clone https://github.com/openstack/monasca-api
cd monasca-api
sudo python setup.py install
```
# NOTE
* Make sure you install all the libraries in "**requirements.txt**". 
* Install **simport >=0.2.dev16**  via `sudo pip install simport`(simport should be 0.2.dev16 or bigger, otherwise api does not work properly.)

# Configuration
If it installs successfully, you will need to make changes to the following two files to reflect your system settings:

* /home/ubuntu/monasca-api/etc/api-config.ini
* /home/ubuntu/monasca-api/etc/api-config.conf

After you change these configuration files you should either run `sudo python setup.py install` command again, or you have to create a symbolic link to /etc/monasca/api-config.ini and  /etc/monasca/api-config.conf.

* We only edit "host=0.0.0.0" in api-config.ini. (This is probably not necessary)
* You must configure the "/home/ubuntu/monasca-api/etc/api-config.conf" file. You must configure the line with "####".







/etc/monasca/api-config.ini
/etc/monasca/api-config.conf

Config file in /usr/local/etc/monasca/api-config.conf

### The roles that are allowed full access to the API.
default_authorized_roles = admin, user, domainuser, domainadmin, monasca-user

### The roles that are allowed to only POST metrics to the API (used by the Monasca Agent).
agent_authorized_roles = admin, monasca-agent (we added admin)

auth_uri = https&#58;//129.10.x.xxx:5000/v3 -->should be version 3