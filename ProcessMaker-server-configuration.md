Here, we are going to view the specific configuration that apply to the use of ProcessMaker server along with GLPI and with the [ProcessMaker plugin](https://github.com/tomolimo/processmaker).

###  Creation of specific skins

Create two ProcessMaker skins, one called `glpi_classic` and one `glpi_neoclassic` based respectively on `classic` and `neoclassic`:

[[images/2016-10-25 14_49_57-new skin.png]]

Please respect the new skin names, as they are used for URL re-write.

You should get:

[[images/2016-10-25 14_58_58-skin list.png]]

Note: these new skins **MUST** not be selected in ProcessMaker web interface, they are required in order to be able to differentiate a URL call from GLPi web interface or from ProcessMaker web interface.

