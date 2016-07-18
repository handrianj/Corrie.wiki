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
			// Updates the view according to the object passed in parameter
	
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