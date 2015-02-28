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
		Object o = param.get(0);
		if(o.getClass().equals(String.class)){
			//set variables used by this plugin
			inputString = (String) o;
			return 0;
		}
		error = true;
		return 1;
	}

##### Step 3: Implement getResult()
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