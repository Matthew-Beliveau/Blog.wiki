Leaving a few commands here so I can remember what I did today later on. 
In openstack I need to open certain ports for IPA to work on my host machine.
To open ports in the command line i can use the: _openstack security group rule create default --protocol tcp --dst-port 88:88 --remote-ip 0.0.0.0/0_ command

I also learned how to source a file: use a . and then put the file name
Example: 
_ . ~/devel/openstack/rdo/keystone.rc _

The source file for the open stack client looks like this:

_unset $( set | awk '{FS="="} /^OS_/ {print }' )_

_export OS_AUTH_URL=https://phx2.cloud.rdoproject.org:$port_

_export OS_USERNAME=username_

_export OS_PASSWORD=password_

_export OS_USER_DOMAIN_NAME=default_

_export OS_PROJECT_DOMAIN_NAME=Default_

_export OS_PROJECT_NAME=username_

_export OS_IDENTITY_API_VERSION=3_

keep checking to /etc/resol.conf if something changes then something went wrong.
