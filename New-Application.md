Before creating a new application you should at least create a new Editor. If you didn't went trough this step go to [this tutorial](https://github.com/handrianj/Corrie/wiki/New-Editor)

Arrived at this tutorial you should have at least one editor ready. 

# Implement Interfaces

## IUser

First you need to implement **IUser**. This interface represents the user trough your whole application so you need to implement it. 

## IDAObject
The IDAObject are the classes that will query the DB in order to get the Business objects. You are free to implement this interface as you wish.

## IDAOProvider
The **IDAOProvider** is the class that will allow you to get the DAO Objects. It will store all the IDAObject and you can get the DAO of an object using the method

	IDAObject getDBAccessForClass(Class<?> clazz);

The method closeSession() should be used to perform operations when you close the user session (clean cache, close connections in all the the IDAObject...)

## IDBSessionService

Then you need to implement a **IDBSessionService**. This service is in charge to manage the DB access for each user. You shoud use **AbstractDBSessionService **wich is a partial implementation of the IDBSessionService. This service will be responsible for doing the login, password check and password update in DB.

## IConstantService (Optional)
Implement the IConstantService. 


# Declare the services into your plugin
Open the activator of your plugin and just register your services manually in it

        /*
	 * (non-Javadoc)
	 *
	 * @see org.eclipse.ui.plugin.AbstractUIPlugin#start(org.osgi.framework.
	 * BundleContext)
	 */
	@Override
	public void start(BundleContext context) throws Exception {
		super.start(context);
		plugin = this;

		// Declaring IDBSessionService
		context.registerService(IDBSessionService.class, new DBSessionServiceDemo(), null);

		// Declaring IConstantService (OPTIONAL)
		context.registerService(IConstantService.class, new ConstantServiceDemo(), null);
	}


# Default launch
Open the manifest of your main editor plugin and add an extension for _org.handrianj.corrie.main.defaultLaunch_ add a new DefaultEditor item.

# Launch/Debug configuration
You can now launch/debug your application. Open the Eclipse Debug configuration. Then go to RAP Application right click and select "New"

![](https://github.com/handrianj/Corrie-wiki/blob/master/pics/Run/run2.PNG)

Then click on the "Bundles" tab, select every corrie plugins as well as your demo plugin. Check that nothing is missing by clicking "Add required blundes" and click on debug


![](https://github.com/handrianj/Corrie-wiki/blob/master/pics/Run/run3.PNG)