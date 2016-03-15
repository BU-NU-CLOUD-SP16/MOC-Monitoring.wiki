## Installation

We follow the instructions on this [page] (https://docs.influxdata.com/influxdb/v0.10/introduction/installation/). We are using version 0.10.1, which is the current stable version of influxDB as of March 2016, and installed on an Ubuntu machine.

## Download
```
curl -sL https://repos.influxdata.com/influxdb.key | sudo apt-key add -
source /etc/lsb-release
echo "deb https://repos.influxdata.com/${DISTRIB_ID,,} ${DISTRIB_CODENAME} stable" | sudo tee /etc/apt/sources.list.d/influxdb.list
```

## Install and Start

```
sudo apt-get update && sudo apt-get install influxdb
sudo service influxdb start
```

