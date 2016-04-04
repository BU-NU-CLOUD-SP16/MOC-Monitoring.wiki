Monasca Agent must installed on the monitored VM. Currently, Monasca Agent is only compatible with Ubuntu (March 2016). 
* [Monasca agent github repository](https://github.com/openstack/monasca-agent)

# Requirements
* Make sure agent VM already has [prerequisites](https://github.com/BU-NU-CLOUD-SP16/MOC-Monitoring/wiki/Prerequisites) installed

* If you are working on staging area then please make sure the monitored VM has a certification file of keystone. If you don't have it, then you have to copy cert file from controller machine.

* Also make sure that there is a registered monitoring service in keystone. Please visit [here](https://github.com/BU-NU-CLOUD-SP16/MOC-Monitoring/wiki/Register-monitoring-service-in-Keystone) for more information (which is going to be used as "monasca_url")

# Set up
Install the dependance sysstat,a linux collection of basic system monitoring tools that monasca-agent will use

For Ubuntu:
```
sudo apt-get install sysstat
```
Install the Monasca agent using pip as follows:
```
sudo pip install --upgrade monasca-agent
```

For Centos7:
```
sudo yum install sysstat
sudo easy_install -U setuptools (Just do it for RHEL)
sudo pip install --upgrade monasca-agent
```

Monasca agent has a script, called "monasca-setup", that should be used to automatically configure the Agent to send metrics to a Monasca API. 
```
sudo monasca-setup --username KEYSTONE_USERNAME --password KEYSTONE_PASSWORD --project_name KEYSTONE_PROJECT_NAME --keystone_url http://URL_OF_KEYSTONE_API:5000/v3
```
The agent configuration files are located in `/etc/monasca/agent`. You must configure the `agent.yaml` file. Configure the line with appended with "####".

```
     Api:  
	   amplifier: 0  
	   backlog_send_rate: 1000  
	   ca_file: /home/ubuntu/ca-cert.ctr #### You have to define the ca_file (in production area we don't need it)
	   insecure: true  
	   keystone_url: https://129.10.x.x:5000/v3 #### Type keystone authentication url. Agent must use keystone authentication v3 
	   max_buffer_size: 1000  
	   password:  #### Type the password; Should be applied in monasca-setup 
	   project_domain_id: null  
	   project_domain_name: null  
	   project_id: null  
	   project_name: #### Type the project name; Should be applied in monasca-setup 
	   url: http://192.168.0.10:8082/v2.0 #### This is the monitoring service url address, keystone authentication should be v2
	   user_domain_id: null  
	   user_domain_name: null  
	   username: #### Type username; Should be applied in monasca-setup  
     Logging:  
	   collector_log_file: /var/log/monasca/agent/collector.log #### Location of log files  
	   forwarder_log_file: /var/log/monasca/agent/forwarder.log  
	   log_level: WARN  
	   statsd_log_file: /var/log/monasca/agent/statsd.log  
     Main:  
	   check_freq: 30  
	   dimensions: {}  
	   hostname: monasca-agent ### Can keep as localhost, or change to appropriate host name
	   sub_collection_warn: 5  
     Statsd:  
	   monasca_statsd_port: 8125  
```
A full explanation of the `agent.yaml` is avaible in the agent at `usr/local/share/monasca/agent/agent.yaml.template`
# Run Monasca Agent
*Note:* Before running, make sure `/var/run/` has permission to write so supervisor can create its necessary `.pid` files. Use the command `sudo chmod 777 /var/run`.

Now the Monasca agent is ready. You can start and stop agent as follows:
```
sudo service monasca-agent start
sudo service monasca-agent stop
```

## Testing
1. Once you started agent, you should see running processes for supervisord, collector, forwarder, and statd. 
2. You can also confirm agent is running properly by checking the log file of each processors which are located in `/var/log/monasca/agent/`


# Metrics
Metrics file are `.yaml` file and located in `/etc/monasca/agent/conf.d`.
The default metrics collected by Agents are 
* cpu.yaml  
* load.yaml
* memory.yaml
* network.yaml 
* vcenter.yaml
* disk.yaml **Note**: you might notice that the collector returns an error for disk about permissions to `/sys/kernel/debug/tracing`. Don't worry, as this does not affect operation.

For learn more about how to add more metrics please visit [here](https://github.com/BU-NU-CLOUD-SP16/MOC-Monitoring/wiki/Metrics-Configuration)
