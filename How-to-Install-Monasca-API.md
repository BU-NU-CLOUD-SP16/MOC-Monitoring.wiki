#How to Install Monasca API

Config file in /usr/local/etc/monasca/api-config.conf

## The roles that are allowed full access to the API.
default_authorized_roles = admin, user, domainuser, domainadmin, monasca-user

## The roles that are allowed to only POST metrics to the API. This role would be used by the Monasca Agent.
agent_authorized_roles = admin, monasca-agent

we added admin)

auth_uri = https://129.10.x.xxx:5000/v3 -->should be version 3