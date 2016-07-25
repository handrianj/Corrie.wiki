Before creating a new application you should at least create a new Editor. If you didn't went trough this step go to [this tutorial](https://github.com/handrianj/Corrie/wiki/New-Editor)

Arrived at this tutorial you should have at least one editor ready. 

# Implement Interfaces

## IUser

First you need to implement **IUser**. This interface represents the user trough your whole application so you need to implement it. 

## IDAOProvider
The **IDAOProvider** is the class that will allow you to get the DAO Objects. It will store all the DAO Objects and you can get the DAO of an object using the method

	IDAObject getDBAccessForClass(Class<?> clazz);

The method closeSession() should be used to perform operations when you close the user session (clean cache, close connections in the IDAObject...)

## IDBSessionService

Then you need to implement a **IDBSessionService**. This service is in charge to manage the DB access for each user. You shoud use AbstractDBSessionService wich is a partial implementation of the IDBSessionService. This service will be responsible for doing the login, password check and password update in DB.