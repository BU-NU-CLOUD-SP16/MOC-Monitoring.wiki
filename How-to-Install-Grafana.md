For complete Grafana tutorial, visit [Grafana official document](http://docs.grafana.org/).

Grafana is a leading open source application for visualizing large-scale measurement data.
It provides a powerful and elegant way to create, share, and explore data and dashboards from your disparate metric databases, either with your team or the world.

### Install Grafana on Ubuntu
`$ wget https://grafanarel.s3.amazonaws.com/builds/grafana_2.6.0_amd64.deb`

`$ sudo apt-get install -y adduser libfontconfig`

`$ sudo dpkg -i grafana_2.6.0_amd64.deb`

For other ways to install Grafana, visit [here](http://docs.grafana.org/installation/).

### Start Grafana Service
`$ sudo service grafana-server start`

This will start the grafana-server process as the grafana user, which was created during the package installation. The default HTTP port is 3000 and default user and group is admin.
For other ways to start Grafana service, visit [here](http://docs.grafana.org/installation/debian/)

To configure the Grafana server to start at boot time:

`$ sudo update-rc.d grafana-server defaults 95 10`

### Logging
By default Grafana will log to /var/log/grafana

### View the Dashboard
Visit: http://hostIP:3000/

Default Username: admin

Default Password: admin

### Bind Data Source to InfluxDB
Data Sources -> Add new.

InfluxDB version is 0.9.

Default InfluxDB port is 8086.

### View the Data from InfluxDB
1) Create new Dashboard.

2) Create new Panel.

3) Select proper data source and table for the panel.

4) Customize the format of panel as you like.

For more customization and query operations, visit [official user guide](http://docs.grafana.org/guides/basic_concepts/).

