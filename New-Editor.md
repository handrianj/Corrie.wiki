# Creating a new editor

## Create a new plugin
I strongly recommend you to use one plug-in for one editor. It will be easy to debug. For this demo we will create a plugin called _org.handrianj.demo_

![](https://github.com/handrianj/Corrie-wiki/blob/master/pics/NewEditor/a.PNG)

![](https://github.com/handrianj/Corrie-wiki/blob/master/pics/NewEditor/b.PNG)

Sometimes the project will already have an error. Just go to plugin MANIFEST.MF and remove the **org.eclipse.ui dependancy** and replace it by **org.eclipse.rap.ui.workbench** instead
##Create the editor 

Then create a class