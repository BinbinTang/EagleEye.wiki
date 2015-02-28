A GUI View plugin is a plugin that can be displayed on the program's main window. It will also add a new button on the program's tool bar.

![graph view plugin](https://github.com/BinbinTang/EagleEye/blob/master/EagleEye/tutorial/1.png)

The above image demonstrates the behaviour of one of such plugins. The plugin draws a graph in the main window. Now let's see how can we develop a plugin like this.

##### Step 1: Create a class which implements the plugin interface

    import java.util.List;
    import eagleeye.api.plugin.Plugin;

    public class GUIdemo implements Plugin{

	@Override
	public String getName() {
		// TODO Auto-generated method stub
		return null;
	}

	@Override
	public Type getType() {
		// TODO Auto-generated method stub
		return null;
	}

	@Override
	public int setAvailablePlugins(List<Plugin> plugins) {
		// TODO Auto-generated method stub
		return 0;
	}

	@Override
	public int setParameter(List param) {
		// TODO Auto-generated method stub
		return 0;
	}

	@Override
	public Object getResult() {
		// TODO Auto-generated method stub
		return null;
	}

	@Override
	public Object getMarkedItems() {
		// TODO Auto-generated method stub
		return null;
	}

	@Override
	public void setMarkedItems(Object markedItems) {
		// TODO Auto-generated method stub
		
	}

	@Override
	public boolean hasError() {
		// TODO Auto-generated method stub
		return false;
	}

    }

##### Step 2: Implement setParameter() , hasError()
GUI View plugins will receive a DBController from main program. DBController is an interface which had been stored in an Object List and passed to this plugin as parameter list. Therefore, we need to first decompose the parameter list and parse the object back to DBController. While doing so, we have to handle possible errors such as wrong input and null.

    @Override
	public int setParameter(List param) {
		error =false;
		if(param == null){
			error = true;
			return 1;
		}	
		if(param.size()!=1){
			error = true;
			return 1;
		}
		Class[] interfaces = o.getClass().getInterfaces();
		if(interfaces[0].equals(DBController.class)){
			dbController = (DBController) o;
			return 0;
		}
		error = true;
		return 1;
	}

    @Override
	public boolean hasError() {
		return error;
	}


##### Step 3: Implement getResult()
GUI Plugin need to return a JavaFX Node Object in order to be displayed by the main program. The following code shows an example of creating such a Node Object. You may create any view objects as long as you return a Node object.

    @Override
	public Object getResult() {
		if(hasError()) return null;
		NumberAxis xAxis = new NumberAxis(1, 31, 1);
        	NumberAxis yAxis = new NumberAxis();
		AreaChart<Number,Number> ac = new AreaChart<Number,Number>(xAxis,yAxis);
        	ac.setTitle("Temperature Monitoring (in Degrees C)");

        	PlotChart();
        
		return (Node) ac;
	}

##### Step 4: Implement getType() 
Returns the correct plugin type.

    @Override
	public Type getType() {
		return Type.GUI_VIEW;
	}

##### Step 5: Implement getName() 
Give your plugin a custom name. This name will be displayed in the tool bar to identify your GUI View.

    @Override
	public String getName() {
		return "Contact History";
	}

##### Step 6: Implement setAvailablePlugins() 
If your GUI View plugin need to use other plugin's results you should store the plugin lists being passed to your plugin at program initialization stage.

    @Override
	public int setAvailablePlugins(List<Plugin> pls) {
		availablePluginList = pls;
		return 0;
	}

##### Step 7: Implement setMarkedItems() , getMarkedItems()
If your plugin allows user to interact and mark files. You should implement these two methods. 

    @Override
	public Object getMarkedItems() {
		List<List<String>> markedFiles = myMarkedFiles.toListList();
		return markedFiles ;
	}
	@Override
	public void setMarkedItems(Object list) {
		myMarkedFiles = new MyMarkedFiles();
		myMarkedFiles.restore((List<List<String>>) list);
	}