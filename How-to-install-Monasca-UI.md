# Get the Code
```
git clone https://git.openstack.org/openstack/monasca-ui.git  # clone monasca-ui
git clone https://git.openstack.org/openstack/horizon.git  # clone horizon
git clone https://github.com/hpcloud-mon/grafana.git  # clone grafana
```

# Set up Horizon
```
cd horizon
./run_tests.sh
cp openstack_dashboard/local/local_settings.py.example openstack_dashboard/local/local_settings.py
```
Go to openstack_dashboard/local/local_setting.py
Comment out the two lines
```
OPENSTACK_HOST = "127.0.0.1"
OPENSTACK_KEYSTONE_URL = "http://%s:5000/v2.0" % OPENSTACK_HOST
```
Add a line
```
OPENSTACK_KEYSTONE_URL = "#your keystone ip address"
```
Change the OPENSTACK_KEYSTONE_DEFAULT_ROLE from "_member_" to "admin".
Uncommet the line
```
OPENSTACK_SSL_CACERT = '/path/to/cacert.pem'
```
Change the value of OPENSTACK_SSL_CACERT to '/etc/ssl/certs/ca-certificates.crt'

# Set up Monasca-UI
```
cp ../monasca-ui/monitoring/enabled/_50_admin_add_monitoring_panel.py openstack_dashboard/enabled/.
ln -s ../monasca-ui/monitoring monitoring
./run_tests.sh #load monasca-client into virtualenv
```

# Set up Grafana
```
cd ..
ln -r -s grafana/src horizon/monitoring/static/grafana
cd grafana
cp config.monasca.js config.js
```

# Start Server
```
./run_tests.sh --runserver
```

