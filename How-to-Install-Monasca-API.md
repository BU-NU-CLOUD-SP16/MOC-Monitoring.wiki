* [Monasca API github repository](https://github.com/openstack/monasca-api)

#Requirements

1. Install [prerequisites] (https://github.com/BU-NU-CLOUD-SP16/MOC-Monitoring/wiki/Prerequisites)
2. **Kafka** (The instructions for installing found [here](https://github.com/BU-NU-CLOUD-SP16/MOC-Monitoring/wiki/How-to-Install-Kafka-MQ)).
3. **InfluxDB** (The instructions for installing found [here](https://github.com/BU-NU-CLOUD-SP16/MOC-Monitoring/wiki/How-to-Install-InfluxDB)).
4. Install Git with command `sudo apt-get install git`
5. Install Java environment with command `sudo apt-get install default-jre` & `sudo apt-get install default-jdk`
5. Install Java maven with command `sudo apt-get install maven`
6. Install Gunicorn (to be able to run monasca-api) with command `sudo apt-get install gunicorn`
7. Requires **monasca-common** from [here](https://github.com/openstack/monasca-common). First git clone this repository and do mvn install.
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

After you change these configuration files you should either run `sudo python setup.py install` command again, or you have to create a symbolic links to these config files;

``` 
sudo ln -s /home/ubuntu/monasca-api/etc/api-config.ini /etc/monasca/api-config.ini
sudo ln -s /home/ubuntu/monasca-api/etc/api-config.conf /etc/monasca/pi-config.conf

```
* We only edit "host=0.0.0.0" in api-config.ini. (This is probably not necessary)
* You must configure the "/home/ubuntu/monasca-api/etc/api-config.conf" file. You must configure the line with "####".
```
DEFAULT]
# logging, make sure that the user under whom the server runs has permission
# to write to the directory.
log_file = monasca-api.log
log_dir = . ### change to /tmp
debug=True

# Identifies the region that the Monasca API is running in.
region = useast

# Dispatchers to be loaded to serve restful APIs
[dispatcher]
versions = monasca_api.v2.reference.versions:Versions
version_2_0 = monasca_api.v2.reference.version_2_0:Version2
metrics = monasca_api.v2.reference.metrics:Metrics
metrics_measurements = monasca_api.v2.reference.metrics:MetricsMeasurements
metrics_statistics = monasca_api.v2.reference.metrics:MetricsStatistics
metrics_names = monasca_api.v2.reference.metrics:MetricsNames
alarm_definitions = monasca_api.v2.reference.alarm_definitions:AlarmDefinitions
alarms = monasca_api.v2.reference.alarms:Alarms
alarms_count = monasca_api.v2.reference.alarms:AlarmsCount
alarms_state_history = monasca_api.v2.reference.alarms:AlarmsStateHistory
notification_methods = monasca_api.v2.reference.notifications:Notifications

[security]
# The roles that are allowed full access to the API.
default_authorized_roles = user, domainuser, domainadmin, monasca-user ## see below

# The roles that are allowed to only POST metrics to the API. This role would be used by the Monasca Agent.
agent_authorized_roles = monasca-agent ## see below

# The roles that are allowed to access the API on behalf of another tenant.
# For example, a service can POST metrics to another tenant if they are a member of the "delegate" role.
delegate_authorized_roles = admin

[messaging]
# The message queue driver to use
driver = monasca_api.common.messaging.kafka_publisher:KafkaPublisher

[repositories]
# The driver to use for the metrics repository
metrics_driver = monasca_api.common.repositories.influxdb.metrics_repository:MetricsRepository

# The driver to use for the alarm definitions repository
alarm_definitions_driver = monasca_api.common.repositories.mysql.alarm_definitions_repository:AlarmDefinitionsRepository

# The driver to use for the alarms repository
alarms_driver = monasca_api.common.repositories.mysql.alarms_repository:AlarmsRepository

# The driver to use for the notifications repository
notifications_driver = monasca_api.common.repositories.mysql.notifications_repository:NotificationsRepository

[dispatcher]
driver = v2_reference

[kafka]
# The endpoint to the kafka server
uri = localhost:9092 ##make sure this is localhost if kafka is installed on same machine

# The topic that metrics will be published too
metrics_topic = metrics

# consumer group name
group = api

# how many times to try when error occurs
max_retry = 1

# wait time between tries when kafka goes down
wait_time = 1

# use synchronous or asynchronous connection to kafka
async = False

# send messages in bulk or send messages one by one.
compact = False

# How many partitions this connection should listen messages on, this
# parameter is for reading from kafka. If listens on multiple partitions,
# For example, if the client should listen on partitions 1 and 3, then the
# configuration should look like the following:
#   partitions = 1
#   partitions = 3
# default to listen on partition 0.
partitions = 0

[influxdb]
# The IP address of the InfluxDB service.
ip_address = 192.168.10.4 ##make sure this is localhost if influx is installed on same machine

# The port number that the InfluxDB service is listening on.
port = 8086

# The username to authenticate with.
user = monasca ## change to appropriate username

# The password to authenticate with.
password = password ##change to appropriate password

# The name of the InfluxDB database to use.
database_name = mon

# Below is configuration for database.
# The order of reading configuration for database is:
# 1) [mysql] section
# 2) [database]
#    url
# 3) [database]
#    host = 127.0.0.1
#    username = monapi
#    password = password
#    drivername = mysq+pymysql
#    port = 3306
#    database = mon
#    query = ""
[mysql]
database_name = mon
hostname = 192.168.10.4
username = monapi
password = password

[keystone_authtoken] ## cahnge to appopiate
identity_uri = http://192.168.10.5:35357
auth_uri = http://192.168.10.5:5000/v3 ## Must be version 3
admin_password = admin
admin_user = admin
dmin_tenant_name = admin
cafile =
certfile =
keyfile =
insecure = false
```
The roles that are allowed full access to the API.

default_authorized_roles = admin, user, domainuser, domainadmin, monasca-user

The roles that are allowed to only POST metrics to the API (used by the Monasca Agent).

agent_authorized_roles = admin, monasca-agent (we added admin)

#Running
To run the server in foreground mode, use:
```
gunicorn -k eventlet --worker-connections=2000 --backlog=1000 --paste ~/monasca-api/etc/api-config.ini
```
To run the server in the background using daemons, use:
```
gunicorn -k eventlet --worker-connections=2000 --backlog=1000 --paste ~/monasca-api/etc/api-config.ini -D
```

#Errors:
We faced with following errors during installation:

* ```gunicorn.errors.HaltServer: <HaltServer 'Worker failed to boot.' 3>```

Then you have to run the server with config parameters

``` gunicorn -k eventlet --worker-connections=2000 --backlog=1000 --paste /etc/monasca/api-config.ini --log-file=- ```

We fixed the errors by installing following libraries;

```
sudo pip install falcon
sudo apt-get install python-oslo-log
sudo apt-get install python-keystonemiddleware
sudo apt-get install python-oslo-middleware
sudo pip install simplejson
sudo pip install voluptuous
sudo pip install kafka
sudo pip install influxdb
sudo pip install pyparsing
sudo pip install pymysql
sudo pip install validate_email

```

Log file for monasca is located in:  ```/tmp/monasca-api.log```
##Note
Make sure paste.deploy is installed to have gunicorn to run. Use the command `sudo pip install PasteDeploy`, and eventlet with `sudo pip install eventlet`