This section provides all information needed to install the ProcessMaker server the right way to be able to use it with the [GLPI Processmaker plugin](https://github.com/tomolimo/processmaker) and GLPI.

## Notes
1. We are using a modified version of the [ProcessMaker Community Edition](https://www.processmaker.com/resources/developer-corner/open-source/) which you can download from our [repository](http://github.com/tomolimo/processmaker-server/releases/latest).
1. ProcessMaker server is not relocatable, i.e. it is not possible to install it in a sub-folder of a web server (for example: "http://my.server.com/processmaker/..."), it must be in a root folder by itself, like explained in the wiki (you may use a virtual host). 
1. ProcessMaker server and GLPI server may share the same MySQL instance, but it's not mandatory.
1. See also [[PHP and MySQL compatibility]] notes
1. at any time, you may refer to the official wiki [ProcessMaker Wiki](http://wiki.processmaker.com/index.php/ProcessMakerDocumentation3_0), but do not install anything at this point.

## As a global instruction list, you may follow these:
1. Download [latest version of ProcessMaker server available here](https://github.com/tomolimo/processmaker-server/releases/latest/)
1. Open the downloaded archive, and extract it onto the desired folder
1. Configure your web server to point to the `/workflow/public_html` folder
1. Configure virtual host:
   1. Configure virtual host for [Apache 2.2](http://wiki.processmaker.com/3.0/ProcessMaker_CentOS_RHEL_Installation#VirtualHost_in_Apache_2.2)
   1. Configure virtual host for [Apache 2.4](http://wiki.processmaker.com/3.0/ProcessMaker_CentOS_RHEL_Installation#VirtualHost_in_Apache_2.4), and for PHP-FPM [Apache 2.4 and PHP-FPM](http://wiki.processmaker.com/Stack_275#Step_6:_Apache_Server_Configuration_to_Include_PHP-FPM)
   1. Configure virtual host for [[Nginx]]
   1. Configure virtual host for [[IIS]]
1. Configure [[Inbound rewrite rules]]
1. Normally, at this step you should be able to start a web page on your web server, see [ProcessMaker Wiki Step 6 of manual installation](http://wiki.processmaker.com/3.0/Windows_Manual_Installation#Step_6:_Setting_up_ProcessMaker), and to configure your default workspace. Don't forget to de-activate MySQL STRICT mode before doing the setup. You may re-enable it after.
1. Install the languages you need. The languages must match the ones that are used in GLPI. A fallback into English is implemented, i.e.: if the language used in GLPI is not available in PM server, then English will be used in the embedded forms viewed in GLPI.

