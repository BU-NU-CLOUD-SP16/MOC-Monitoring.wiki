#How to Monitor Openstack VMs

The Libvirt plugin provides metrics for virtual machines when run on the hypervisor server. 

# Requirements

* [Install Monasca-Agent](https://github.com/BU-NU-CLOUD-SP16/MOC-Monitoring/wiki/How-to-Install-Monasca-Agent) on Compute Node.

* Make sure ```nova-compute``` is running and ```nova.conf``` config file is readable by the Monasca Agent user

* ```python-novaclient``` is installed. (If it is installed don't reinstall it)

# Configuration

* Create a ```libvirt.yalm``` file under ```/etc/monasca/agent/conf.d```
* Edit ```libvirt.yalm``` file based on ```nova.conf``` under ```[keystone_authtoken]```

Example ```libvirt.yalm```
```
init_config:
    admin_password: xxx
    admin_user: nova
    admin_tenant_name: services
    identity_uri: 'https://xxx.xxx.xxx.xxx:5000/v2.0'
    region_name: 'MOC_Kaizen'
    cache_dir: /dev/shm
    nova_refresh: 1200
    metadata:
    - scale_group
    vm_probation: 300
    alive_only: false
instances:
- {}
```

# RUN

```sudo service monasca-agent start```