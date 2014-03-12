Not all [JFreeChart chart types](http://www.jfree.org/jfreechart/api/javadoc/org/jfree/chart/ChartFactory.html) are available (yet), only the following [CategoryDataset](http://www.jfree.org/jfreechart/api/javadoc/org/jfree/data/category/CategoryDataset.html) and [PieDataset](http://www.jfree.org/jfreechart/api/javadoc/org/jfree/data/general/PieDataset.html) based charts are available:

* AreaChart
* BarChart,
* BarChart3D
* LineChart
* LineChart3D
* MultiplePieChart
* MultiplePieChart3D
* PieChart
* PieChart3D
* RingChart
* SpiderWebChart
* StackedAreaChart
* StackedBarChart
* StackedBarChart3D
* WaterfallChart.

The function documentation always return the most recent list of supported charts. 

Support for additional charts requires a XML definition and a related XML parser for dataset types:
BoxAndWhiskerCategoryDataset, XYDataset, XYZDataset, OHLCDataset, IntervalCategoryDataset, IntervalXYDataset, TableXYDataset, WaferMapDataset 