Monasca Agent must installed on the monitored VM.


1. `sudo apt-get install python-pip`

   `sudo pip install --upgrade pip`

2. You must install the Monasca agent using pip as follows:

  `  sudo pip install monasca-agent`


Api:  
	amplifier: 0  
	backlog_send_rate: 1000  
	ca_file: /home/ubuntu/ca-cert.ctr   #You have to define the ca_file (in production area we don't need it)  
	insecure: true  
	keystone_url: https://129.10.x.x:5000/v3 #Type keystone authentication url. Agent must use keystone authentication v3  
	max_buffer_size: 1000  
	password: xxxxx #Type the password  
	project_domain_id: null  
	project_domain_name: null  
	project_id: null  
	project_name:xxxxx #Type the project name  
	url: http://192.168.0.10:8082/v2.0 #This is the monitoring service url address, keystone authentication should be v2  
	user_domain_id: null  
	user_domain_name: null  
	username: #type username  
Logging:  
	collector_log_file: /var/log/monasca/agent/collector.log #Define location of log files  
	forwarder_log_file: /var/log/monasca/agent/forwarder.log  
	log_level: WARN  
	statsd_log_file: /var/log/monasca/agent/statsd.log  
Main:  
	check_freq: 30  
	dimensions: {}  
	hostname: monasca_agent  
	sub_collection_warn: 5  
Statsd:  
	monasca_statsd_port: 8125  
1. 


`

Api:  
	amplifier: 0  
	backlog_send_rate: 1000  
	ca_file: /home/ubuntu/ca-cert.ctr   #You have to define the ca_file (in production area we don't need it)  
	insecure: true  
	keystone_url: https://129.10.x.x:5000/v3 #Type keystone authentication url. Agent must use keystone authentication v3  
	max_buffer_size: 1000  
	password: xxxxx #Type the password  
	project_domain_id: null  
	project_domain_name: null  
	project_id: null  
	project_name:xxxxx #Type the project name  
	url: http://192.168.0.10:8082/v2.0 #This is the monitoring service url address, keystone authentication should be v2  
	user_domain_id: null  
	user_domain_name: null  
	username: #type username  
Logging:  
	collector_log_file: /var/log/monasca/agent/collector.log #Define location of log files  
	forwarder_log_file: /var/log/monasca/agent/forwarder.log  
	log_level: WARN  
	statsd_log_file: /var/log/monasca/agent/statsd.log  
Main:  
	check_freq: 30  
	dimensions: {}  
	hostname: monasca_agent  
	sub_collection_warn: 5  
Statsd:  
	monasca_statsd_port: 8125  

`