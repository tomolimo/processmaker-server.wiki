This section will give you some hints to be sure of correct configuration of Processmaker server in order to be able to run it with GLPI ProcessMaker plugin.


### Check [[Languages]]
### Check [[Skins]]
### Case List Cache Builder
This can also be used to reset the DB server access with the 'Setup MySQL Root Password'
[[images/2017-05-09 11_14_09-(cases list cache builder).png]]

### Clear Cache
To clear server cache and to force reload of form metadata and html template cache

[[images/2017-05-09 11_16_32-(clear cache).png]]


### System
To define timezone of the server, the memory limit, and the session lifetime (session duration). 

[[images/2017-05-09 11_18_33-(system).png]]

Notes:
1. Proxy is not used by GLPI ProcessMaker plugin
1. Session lifetime (=duration) **must** be greater or equal to GLPI session lifetime

### System Information
[[images/2017-05-09 11_19_19-(system information).png]]

### Check PM requirements
[[images/2017-05-09 11_20_55-(check pm requirements).png]]


### PHP Information
This is the phpinfo() page.

[[images/2017-05-09 13_23_29-(php information).png]]