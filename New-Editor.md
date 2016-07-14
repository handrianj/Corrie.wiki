# Creating a new editor

## Create a new plugin
I strongly recommend you to use one plug-in for one editor. It will be easy to debug. For this demo we will create a plugin called _org.handrianj.demo_

![](https://github.com/handrianj/Corrie-wiki/blob/master/pics/NewEditor/a.PNG)

![](https://github.com/handrianj/Corrie-wiki/blob/master/pics/NewEditor/b.PNG)

Sometimes the project will already have an error. Just go to plugin MANIFEST.MF and remove the **org.eclipse.ui dependency** and replace it by **org.eclipse.rap.ui.workbench** instead.


##Create the editor 

Then create a class DemoEditor and extend the class AbstractCorrieEditor (normally the wizard will ask you if you want to use the bundle "**org.handrianj.corrie.editors.util**" which is necessary).

WARNING : AbstractCorrieEditor is a generic class, you must specify which kind of object o you want to display in your editor.

For the demonstration, I will use Object as the type used by the DemoEditor. You should obtain the following result.

     package org.handrianj.demo;

     import org.eclipse.ui.IEditorInput;
     import org.eclipse.ui.IEditorSite;
     import org.eclipse.ui.PartInitException;
     import org.handrianj.corrie.editors.util.editors.AbstractCorrieEditor;

     public class DemoEditor extends AbstractCorrieEditor<Object>{

	@Override
	public String getID() {
		// TODO Auto-generated method stub
		return null;
	}

	@Override
	public void languageChanged() {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void init(IEditorSite site, IEditorInput input) throws PartInitException {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void setFocus() {
		// TODO Auto-generated method stub
		
	}
    }


Now override the method `createPartControl(Composite parent)` in your new class 

     @Override
    public void createPartControl(Composite parent) {
		// TODO Auto-generated method stub
		super.createPartControl(parent);
	}

Implement the `init(IEditorSite site, IEditorInput input)` method : 

	@Override
	public void init(IEditorSite site, IEditorInput input) throws PartInitException {
		setSite(site);
		setInput(input);
	}