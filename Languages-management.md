#Language system explanation
In order to keep the system flexible the texts are not hardcoded into the application. They are provided via specific classes dedicated to give the text. All these classes are then injected into the software via extension points.

The whole language system is managed by the ILanguageManagerService.

Here are the main points :

* Declare a new language

* Create a language file class for your texts (Implement AbstractLanguageDataProvider)

* Use the language file in your classes

#Create a new language
To create a new language, go to your main plugin declare a new extension for **org.handrianj.corrie.languagemanager.languages** 

![](https://github.com/handrianj/Corrie-wiki/blob/master/pics/Language/ExtensionPoint.PNG)

Be careful, the langID attribute should be an integer.


#Implement AbstractLanguageDataProvider 
You can directly extends the class AbstractLanguageDataProvider to avoid recoding critical components.

	package org.handrianj.demo;
	
	import java.util.Map;
	
	import org.handrianj.corrie.languagemanager.service.AbstractLanguageDataProvider;
	
	public class DemoLang extends AbstractLanguageDataProvider{
	
		@Override
		public String getPluginID() {
			// returns the ID of the plugin
			return null;
		}
	
		@Override
		public Map<String, String> getDefaultTextsMap() {
			// returns a map linking the text keys to the texts
			return null;
		}
	
		@Override
		protected Map<String, String> getTextMapForLang(int id) {
			// returns a map linking the text keys to the texts depending on the language ID 
			return null;
		}
	
	}

After doing that, you should declare the extension for **org.handrianj.corrie.languagemanager.langProvider** and declare your lang file


![](https://github.com/handrianj/Corrie-wiki/blob/master/pics/Language/extensionPointProvider.PNG)


#Use the Language File in your class
Usually to setup a text on a SWT widget you d it the following way

		Label lblText = new Label(composite, SWT.NONE);
		lblText.setText("Text");

Now in order to call the right language text you can use the ILanguage manager by Calling the function 

	String getMessage(String pluginID, String key, UISession session);

In our previous example it means we change the setText call

		Label lblText = new Label(composite, SWT.NONE);
		lblText.setText(ServiceRegistry.getLanguageManagerService().getMessage("org.handrianj.demo", "TextKey", RWT.getUISession()));

Please note the use of the ServiceRegistry (from the **org.handrianj.corrie.serviceregistry** plugin) to quickly retrieve the ILanguageManagerService.