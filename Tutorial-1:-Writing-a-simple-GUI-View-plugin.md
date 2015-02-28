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

##### Step 2: Implement setParameter()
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

##### Step 3: Implement getResult()
GUI Plugin need to return a JavaFX Node Object in order to be displayed by the main program. The following code shows an example of creating such a Node Object. You may create any view objects as long as you return a Node object.

    @Override
	public Object getResult() {
		NumberAxis xAxis = new NumberAxis(1, 31, 1);
        NumberAxis yAxis = new NumberAxis();
		AreaChart<Number,Number> ac = 
            new AreaChart<Number,Number>(xAxis,yAxis);
        ac.setTitle("Temperature Monitoring (in Degrees C)");
 
        XYChart.Series seriesApril= new XYChart.Series();
        seriesApril.setName("April");
        seriesApril.getData().add(new XYChart.Data(1, 4));
        seriesApril.getData().add(new XYChart.Data(3, 10));
        seriesApril.getData().add(new XYChart.Data(6, 15));
        seriesApril.getData().add(new XYChart.Data(9, 8));
        seriesApril.getData().add(new XYChart.Data(12, 5));
        seriesApril.getData().add(new XYChart.Data(15, 18));
        seriesApril.getData().add(new XYChart.Data(18, 15));
        seriesApril.getData().add(new XYChart.Data(21, 13));
        seriesApril.getData().add(new XYChart.Data(24, 19));
        seriesApril.getData().add(new XYChart.Data(27, 21));
        seriesApril.getData().add(new XYChart.Data(30, 21));
        
        XYChart.Series seriesMay = new XYChart.Series();
        seriesMay.setName("May");
        seriesMay.getData().add(new XYChart.Data(1, 20));
        seriesMay.getData().add(new XYChart.Data(3, 15));
        seriesMay.getData().add(new XYChart.Data(6, 13));
        seriesMay.getData().add(new XYChart.Data(9, 12));
        seriesMay.getData().add(new XYChart.Data(12, 14));
        seriesMay.getData().add(new XYChart.Data(15, 18));
        seriesMay.getData().add(new XYChart.Data(18, 25));
        seriesMay.getData().add(new XYChart.Data(21, 25));
        seriesMay.getData().add(new XYChart.Data(24, 23));
        seriesMay.getData().add(new XYChart.Data(27, 26));
        seriesMay.getData().add(new XYChart.Data(31, 26));
        
        ac.getData().addAll(seriesApril, seriesMay);
        ac.setTitle("Contact History");
	    System.out.println("chart initialized");
		return ac;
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