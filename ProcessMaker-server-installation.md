This section provides all information needed to install the ProcessMaker server the right way to be able to use it with the plugin and GLPI.

We are using a modified version of the [ProcessMaker Community Edition](http://www.processmaker.com/community-support) which you can download from current [repository](http://github.com/tomolimo/processmaker-server/releases/latest).

We are also doing a lot of references to the [ProcessMaker Wiki](http://wiki.processmaker.com/index.php/ProcessMakerDocumentation3_0).

## Installation of ProcessMaker server is quite easy:
Notes:
1. We are currently using the [3.0.1.8-RE-1.2 release](https://github.com/tomolimo/processmaker-server/releases/tag/3.0.1.8.RE.1.2) on our production server. This version is based on the Community Edition v3.0.1.8.
1. ProcessMaker server is not relocatable, i.e. it is not possible to install it in a sub-folder of a web server (for example: "http://my.server.com/processmaker/..."), it must be in a root folder by itself, like explained in the wiki (you may use a virtual host). 
1. ProcessMaker server and GLPI server may share the same MySQL instance, but it's not mandatory.
1. See also [[PHP and MySQL compatibility]] notes
1. at any time, you may refer to the official wiki, but do not install anything at this point.

### As a global instruction list, you may follow these:

1. Download [latest version of ProcessMaker server available here](https://github.com/tomolimo/processmaker-server/releases/latest/)
1. Open the downloaded archive, and extract it onto the desired folder
1. Configure your web server to point to the `/workflow/public_html` folder
1. PHP should already be installed and configured for your web server, I will not detail this point as so many tutorials already exist for that. Pay attention to the version that must be used for ProcessMaker (check the ProcessMaker official wiki).
1. Configure virtual host:
   1. Configure virtual host for[Apache 2.2](http://wiki.processmaker.com/3.0/ProcessMaker_CentOS_RHEL_Installation#VirtualHost_in_Apache_2.2)
   1. Configure virtual host for[Apache 2.4](http://wiki.processmaker.com/3.0/ProcessMaker_CentOS_RHEL_Installation#VirtualHost_in_Apache_2.4)
   1. Configure virtual host for [[IIS]]
1. Configure [[Inbound rewrite rules]]
1. Normally, at this step you should be able to start a web page on your web server, see [ProcessMaker Wiki Step 6 of manual installation](http://wiki.processmaker.com/3.1/Windows_Manual_Installation#Step_6:_Setting_up_ProcessMaker), and to configure your default workspace.


After this default configuration, to continue with dedicated configuration see [[ProcessMaker server configuration]]
