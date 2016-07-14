Corrie relies on a number of OSGI services to have a standardized behavior. An OSGI service is shared with all the applications instances so we usually use it to regroup common datas (such as languages texts or share pictures).

#The Application Manager Service
Plugin name : **com.handrianj.corrie.applicationManagerService**

Role : The application manager service is used to store the Application Configurations. An application configuration is defined by a Default Editor and a Default Perspective.

Extensions provided : NONE

#The Editor pilot service
Plugin name : **com.handrianj.corrie.editorPilotService**

Role : The Editor pilot service is in charge of doing editors operations (close, open, hide....). If you want to open an editor from a view or another editor, the use of the editor pilot service is recommended to avoid any dependency cycle.

Extensions provided : NONE


#The Language manager
Plugin name : **com.handrianj.corrie.languageManager**

Role : The language manager service is in charge of reading the language files and store them. Whenever you need a text you should use the language manager to retrieve this text. It will make sure the text will be retrieved in the right language. This package use classes called LanguageDataProvider to retrieve text files.

Extensions provided :
* **com.handrianj.corrie.languagemanager.defaults** : This extension point is used to provide the defaults texts using an AbstractLanguageDataProvider  (if you didn't define any text language for the Corrie plugins, the default text will be used)
* **com.handrianj.corrie.languagemanager.langProvider** : This extension point is used to provide defaults texts using AbstractLanguageDataProvider. These files will override any default file provided by the same plugin.
* **com.handrianj.corrie.languagemanager.languages** : This extension point is used to provide the languages used by the application. A Language is defined by an ID and a name.