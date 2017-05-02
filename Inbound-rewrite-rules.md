**This section describes the Inbound rewrite rules.**

Rewrite Module must already be installed. 
### For Apache
The following lines of the configuration file must be modified:

    RewriteEngine On
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteRule ^(.*)$ /app.php [QSA,L]
Into

    RewriteEngine On
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteRule ^(.*)$ /glpi/app.php [QSA,L]

### For IIS
The correct setting is already included into the web.config file delivered by the 3.0.1.8-RE-1.2 release

### For Nginx
See the [[Nginx]] setting page, as it is already included

