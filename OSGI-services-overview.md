Corrie relies on a number of OSGI services to have a standardized behavior. An OSGI service is shared with all the applications instances so we usually use it to regroup common datas (such as languages texts or share pictures).

#The Application Manager Service (IApplicationManagerService)
Plugin : **com.handrianj.corrie.applicationManagerService**

Role : The application manager service is used to store the Application Configurations. An application configuration is defined by a Default Editor and a Default Perspective.

Extensions provided: NONE

#The Constant Service (IConstantService) - Optional
Plugin : **com.handrianj.corrie.dblink**

Role : In order to reduce the number of database calls, we use the constant service to store every regular values (Countries, Provinces, Cities, Age range...). Please note that **for now** the constant service does not update regularly and a reboot of the application is necessary to update the datas.

Extensions provided : NONE

#The DB session Service (IDBSessionService)
Plugin : **com.handrianj.corrie.dblink**

Role : This service is used to store manage the Database sessions for every user. It is responsible for opening/closing sessions as well as IDAOProvider access.
An IDAOProvider is a class that is used to provide the DAO class for each business object.

Extensions provided : NONE

#The Editor pilot service (IEditorPilotService)
Plugin : **com.handrianj.corrie.editorPilotService**

Role : The Editor pilot service is in charge of doing editors operations (close, open, hide....). If you want to open an editor from a view or another editor, the use of the editor pilot service is recommended to avoid any dependency cycle.

Extensions provided : NONE


#The Language manager (ILanguageManagerService)
Plugin name : **com.handrianj.corrie.languageManager**

Role : The language manager service is in charge of reading the language files and store them. Whenever you need a text you should use the language manager to retrieve this text. It will make sure the text will be retrieved in the right language. This package use classes called LanguageDataProvider to retrieve text files.

Extensions provided :
* **com.handrianj.corrie.languagemanager.defaults** : This extension point is used to provide the defaults texts using an AbstractLanguageDataProvider  (if you didn't define any text language for the Corrie plugins, the default text will be used)
* **com.handrianj.corrie.languagemanager.langProvider** : This extension point is used to provide defaults texts using AbstractLanguageDataProvider. These files will override any default file provided by the same plugin.
* **com.handrianj.corrie.languagemanager.languages** : This extension point is used to provide the languages used by the application. A Language is defined by an ID and a name.


#The Session Manager (ISessionManager)
Plugin name : **com.handrianj.corrie.sessionmanager**

Role : Session manager is used to manage the UI Session during the whole application lifecycle. It knows which instance is linked with which User. Two navigators have different instance of the application and even two tabs in the same navigator have different instances.

Extensions provided :
* **com.handrianj.corrie.sessionmanager.sessiondelegate** : The session delegate (implements ISessionManagerDelegate) is used to perform operations specific to the application using the framework. For example if you need to perform more things into the closeSessions or in the other way if you need to perform specific operations during login phase.


#The Views Manager (IViewsManagerService)
Plugin name : **com.handrianj.corrie.viewsmanager**

Role : The views manager service is used to store views for a perspective. It is used by the Editor pilot service to update the views input

Extensions provided :
* **com.handrianj.corrie.viewsManager.view** : Provides an extension point to declare the views