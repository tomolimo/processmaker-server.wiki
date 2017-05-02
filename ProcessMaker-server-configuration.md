Here, we are going to view the specific configuration that apply to the use of ProcessMaker server along with GLPI and with the [ProcessMaker plugin](https://github.com/tomolimo/processmaker).

##  Creation of specific skins

Create two ProcessMaker skins, one called `glpi_classic` and one `glpi_neoclassic` based respectively on `classic` and `neoclassic`:

[[images/2016-10-25 14_49_57-new skin.png]]

Please respect the new skin names, as they are used for Javascript compatibility between GLPI forms and Processmaker forms.

You should get:

[[images/2016-10-25 14_58_58-skin list.png]]

Note: these new skins **MUST** not be selected in ProcessMaker web interface, they are required in order to be able to differentiate a URL call from GLPI web interface or from ProcessMaker web interface.

## Modification of Roles
To be able to get all information of a process, you need to adjust roles:
[[images/role list.png]]
To edit role permissions: select it in role list, and click 'Permissions' [[images/role list permissions button.png]]: you should see the permission list, click on 'Edit Permissions'.


### PROCESSMAKER_ADMIN
Be sure that all available permissions are assigned to this admin role.
[[images/permissions for admin role.png]]

### PROCESSMAKER_MANAGER
We are not currently using this role.

### PROCESSMAKER_OPERATOR
Be sure that following permissions are assigned to this operator role.
[[images/permissions for operator role.png]]


## Creation of default ProcessMaker admin user

