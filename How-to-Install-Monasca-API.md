#How to Install Monasca API


#Requirements

1. **Kafka** (The instructions for installing **Kafka** can be found[here](https://github.com/BU-NU-CLOUD-SP16/MOC-Monitoring/wiki/How-to-Install-Kafka-MQ).
2. **InfluxDB** (The instructions for installing **InfluxDB** can be found[here](https://github.com/BU-NU-CLOUD-SP16/MOC-Monitoring/wiki/How-to-Install-InfluxDB). 
3. Requires **monasca-common** from [https://github.com/openstack/monasca-common](https://github.com/openstack/monasca-common) First git clone this repository and do mvn install.
```
git clone git@github.com:openstack/monasca-common.git
cd java
mvn clean package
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
git clone git@github.com:openstack/monasca-api.git
cd monasca-api
sudo python setup.py install
```

Config file in /usr/local/etc/monasca/api-config.conf

## The roles that are allowed full access to the API.
default_authorized_roles = admin, user, domainuser, domainadmin, monasca-user

## The roles that are allowed to only POST metrics to the API (used by the Monasca Agent).
agent_authorized_roles = admin, monasca-agent

we added admin)

auth_uri = https://129.10.x.xxx:5000/v3 -->should be version 3