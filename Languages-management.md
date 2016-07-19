#Language system explanation
In order to keep the system flexible the texts are not hardcoded into the application. They are provided via specific classes dedicated to give the text. All these classes are then injected into the software via extension points.

Here are the main points :

* Declare a new language

* Create a language file class for your texts

* Use the language file in your classes

#Create a new language
To create a new language, go to your main plugin declare a new extension for **org.handrianj.corrie.languagemanager.languages** 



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
