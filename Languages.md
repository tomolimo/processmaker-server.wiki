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


## Language list
You should get a language list that'll look more or less to the one below:

[[images/2017-05-09 11_12_07-(Languages).png]]
