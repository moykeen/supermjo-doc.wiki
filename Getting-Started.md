# First tutorial

More advanced tutorials are provided in [[Example]]

### Import data

Download these example CSV files.
[temperature-Japan.csv](temperature-Japan.csv "ALT CSV"),
[temperature-Sydney.csv](temperature-Sydney.csv "ALT CSV").
Drop them onto the chart view or source list pane. The
dock icon also accepts drop.
![screen shot](images/gs1.png)

You'll then immediately get the following line chart.
![screen shot](images/gs4.png)

### Edit series
Select 'Tokyo' in the source list to display and control its details
in the pane named 'Series properties'.
If you want to start over, press Ctrl-Z to get your changes undone.

* You can select multiple series in the source list so that edits you make are applied to the selections simultaneously.
  * Press Ctrl-A to select all. Or, select the first row named 'Data Sources' which is equivalent to select all the rows.

'temperature-Sydney.csv' has been given its source CSV filename as is, because any legend title was specified in the source, which should of course be modified as 'Sydney'. Now we get:

![screen shot](images/gs5.png)

### Edit axis and viewport

To further beautify the chart, adjust the viewport
in the 'view scale' pane and decorate axes in the 'axis settings' pane.
As in the following image, we added name labels to the axes and rectified the view ranges by directly typing number into the text boxes. For X axis, we specified a tick interval by changing 'auto' to a specific number. For Y axis, minor ticks were added by increasing the stepper.


![screen shot](images/gs6.png)

### Draw objects

Let's annotate the chart with objects. You can do this just as in other drawing applications.


![screen shot](images/gs7.png)

### Export to image

To export the drawn chart into an image file,
click 'Export image' in the toolbar.

![screen shot](images/gs8.png)


# Overview of interface

### Inspector pane
Basically, every edit to the chart is done
in the inspector pane, which contains various controllers
arranged in a categorized manner. Each category is foldable by clicking its header.

![screen shot](images/gs2.png)


### Source list pane
The lefthand source list pane displays the list of the imported data.
The contents of a selected item are also shown in the mini spread sheet underneath.

A grouped item denotes multiple series are imported from the same
source file.
Note that this grouping is to just ease management: you can regroup
series as you like without affect the chart.

![screen shot](images/gs3.png)
<img src="images/gs3.png" width="50px"/>
