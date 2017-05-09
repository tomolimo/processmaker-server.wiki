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
To edit role permissions: select it in role list, and click 'Permissions' 
[[images/role list permissions button.png]]
You should see the permission list, then click on 'Edit Permissions'.


### PROCESSMAKER_ADMIN
Be sure that all available permissions are assigned to this admin role.
[[images/permissions for admin role.png]]

### PROCESSMAKER_MANAGER
We are not currently using this role.

### PROCESSMAKER_OPERATOR
Be sure that following permissions are assigned to this operator role.
[[images/permissions for operator role.png]]

## Creation of default GLPI user group
In order to ease assignment of tasks to any user in GLPI, create a default group that will receive (during user/group synchronization) all GLPI user. Name it, for example 'GLPI Users' (any name will do).

## Localization, internationalization, languages
You must install in PM server the default GLPI language, otherwise languages will not match between GLPI and PM server.
PM server supports several languages (see: <https://sourceforge.net/projects/processmaker/files/Translations/> and this: <http://wiki.processmaker.com/3.0/Languages#Installing_Additional_Translations>.
Prefer a more recent file for translation and also use only a **primary language translation file** (i.e.: use processmaker.fr.po and not processmaker.fr-FR.po). Event if you download a file that seems to be a primary language file, please check this mandatory setting directly in the po file itself using any text editor.

If primary language file doesn't exist, then just edit the po file with any text editor and empty the **X-Poedit-Country**.

Before:

    msgid ""
    msgstr ""
    "Project-Id-Version: ProcessMaker 3.0.1.8.patch1\n"
    "POT-Creation-Date: \n"
    "PO-Revision-Date: 2016-09-22 08:32:57\n"
    "Last-Translator: \n"
    "Language-Team: Colosa Developers Team <developers@colosa.com>\n"
    "MIME-Version: 1.0\n"
    "Content-Type: text/plain; charset=utf-8\n"
    "Content-Transfer_Encoding: 8bit\n"
    "X-Poedit-Language: French\n"
    "X-Poedit-Country: France\n"
    "X-Poedit-SourceCharset: utf-8\n"
    "Content-Transfer-Encoding: 8bit\n"

After:

    msgid ""
    msgstr ""
    "Project-Id-Version: ProcessMaker 3.0.1.8.patch1\n"
    "POT-Creation-Date: \n"
    "PO-Revision-Date: 2016-09-22 08:32:57\n"
    "Last-Translator: \n"
    "Language-Team: Colosa Developers Team <developers@colosa.com>\n"
    "MIME-Version: 1.0\n"
    "Content-Type: text/plain; charset=utf-8\n"
    "Content-Transfer_Encoding: 8bit\n"
    "X-Poedit-Language: French\n"
    "X-Poedit-Country: \n"
    "X-Poedit-SourceCharset: utf-8\n"
    "Content-Transfer-Encoding: 8bit\n"
