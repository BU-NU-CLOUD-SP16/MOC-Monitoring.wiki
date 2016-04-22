* [Offical Plugin Documentation](https://github.com/openstack/monasca-agent/blob/master/docs/Plugins.md)
* [Offical Metric Documentation](https://github.com/openstack/monasca-agent/blob/master/docs/MonascaMetrics.md)

# Creating plugins
## Using default supplied plugins
Either using the format provided by the official documentation, or the example yamls, create a yaml file with the exact name in `etc/monasca/agent/conf.d`. Restarting the agent with `sudo service monasca-agent restart`should get the plugin to be automatically recognized.

##  Placing custom plugins
To create custom plugins, follow the format of existing plugins, such as `cpu.py` in the python file location. Mainly, follow the `init()` and `check()` methods, and have data be used by monasca with the `gauge(key, value, dimensions)` method builtin to monasca checks (dimensions can be initialized with a none argument).For every plugin created, put the python file with the other python plugins, and the custom plugin's configuration.yaml in `/etc/monasca/agent/conf.d`.

# Plugin file Locations
**Configuration .yaml**:
`/etc/monasca/agent/conf.d`

**Example configuration .yaml**:
* In Ubuntu: `/usr/local/share/monasca/agent/conf.d`
* In Centos: `/usr/share/monasca/agent/conf.d/`

**Python files**:
* In Ubuntu:`/usr/local/lib/python2.7/dist-packages/monasca_agent/collector/checks_d`
* In Centos:`/usr/lib/python2.7/site-packages/monasca_agent/collector/checks_d/`