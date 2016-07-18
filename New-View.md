#Content
1. [Creating New plugin](#creating-new-plugin)

2. [Implementing the view](#implementing-the-view)

3. [Declaring the extensions](#declaring-the-extensions)

#Creating New plugin

Creating a new plugin has already been explained [here](New-Editor#create-a-new-plugin)

#Implementing the view

Your new view should extends **ViewPart **(as any view would do) but also implements **ICorrieView**. I will call my class DemoView and this is my result.

	package org.handrianj.demo;
	
	import org.eclipse.swt.widgets.Composite;
	import org.eclipse.ui.part.ViewPart;
	import org.handrianj.corrie.viewsmanager.ui.ICorrieView;
	
	public class DemoView extends ViewPart implements ICorrieView {
	
		@Override
		public void updateInput(Object input) {
			// Updates the Widgets according to the object passed in parameter
	
		}
	
		@Override
		public void createPartControl(Composite parent) {
			// TODO Auto-generated method stub
	
		}
	
		@Override
		public void setFocus() {
			// TODO Auto-generated method stub
	
		}
	
	}

Once this is done, you can implement your view.



#Declaring the extensions

After implementing your view you have to declare some extensions points in order to make it work.

First of all is declaring an extension point for the view (**org.eclipse.ui.views**, check on the Lars Vogel website to see examples). 

Then create an extension for **org.handrianj.corrie.viewsmanager.view** and add View. Select the ID of the view as well as the Perspecive ID that will contain this view (choosing the default empty perspective this time).

![](https://github.com/handrianj/Corrie-wiki/blob/master/pics/NewView/extensionV.PNG?raw=true)



Then use the ##org.eclipse.ui.perspectiveExtensions## to define the layout of your view depending on the perspective.

After declaring the extension point, use a perspectiveExtension. In the TargetID field use the perspective ID you specified in the previous paragraph.


![](https://github.com/handrianj/Corrie-wiki/blob/master/pics/NewView/extensionV2.PNG?raw=true)


Finally, add a View Element to the perspectiveExtension element to define the view layout. Use the ID of your view and finally set up the layout as you want.


![](https://github.com/handrianj/Corrie-wiki/blob/master/pics/NewView/extensionV3.PNG?raw=true)

