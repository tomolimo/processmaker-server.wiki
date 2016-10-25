Here, we are going to view the specific configuration that apply to the use of ProcessMaker server along with GLPi and with the [ProcessMaker plugin](https://github.com/tomolimo/processmaker).

###  Creation of specific skins

Create two ProcessMaker skins, one called `glpi_classic` and one `glpi_neoclassic` based respectively on `classic` and `neoclassic`:

![New skin](images/2016-10-25 14_49_57-(new skin).png).

Please respect the new skin names, as they are used for URL re-write.

You should get:

![skin list](images/2016-10-25 14_58_58-(skin list).png)

Note: these new skins **MUST** not be selected in ProcessMaker web interface, they are required in order to be able to differentiate a URL call from GLPi web interface or from ProcessMaker web interface.


### Creation of specific URL re-write rules:

In order to prevent any CORS problems in Javascript scripts between GLPi pages and ProcessMaker pages, we need to define a common `document.domain` name. For this I provide the `web.config` file (for IIS) which is in the `workflow/public_html` web folder. This file includes three `outboundRules`, and one `preCondition`. The `preCondition` is used by the `outboundRules`.

