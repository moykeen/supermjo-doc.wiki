
Selecting item(s) in the source list pane and
editing their properties in 'Series Properties' pane
are the basic routine.
You can also control a number of advanced parameters
in the panels 'Coordinates' and 'Advanced Plot Parameters'.


## Source List

<img src="images/esp1.png" width="300px"/>

* This pane displays the list of the imported data.
The contents of a selected item are also shown in the mini spread sheet underneath.

* For the time being, you cannot edit values in this sheet. (Just for monitoring values)

* A grouped items indicate multiple series are imported from the same
source file.
  * Note that this grouping is to just ease management: you can regroup
series as you like without affect the resultant chart. To do this, click 'Re-group selection' from the context menu.

* You can change the order of series by drag & drop.
  * Note that reordering can be done within the same hierarchy.

* To temporarily hide a series, toggle the associated checkbox. To permanently delete it, hit DEL or Backspace.

* The command 'Add a dummy series (accessible from the context menu) is useful when you want to add an empty series just to display a legend.

* Use 'Import from clipboard' to import text data from other applications. Table data in Numbers or Excel can also be transferred via this command.

* 'Twinkle' is an unique feature of Super-Mjograph that makes the selected series twinkle to appeal in the chart, in hope to help identify the one among many series.
  * You can also do this command by just double-clicking an item.
  * To avoid rendering delay, this command is turned off for very long series.
  * You can also highlight one plot point by double-clicking the corresponding row in the mini spread sheet.

[![https://gyazo.com/70cfad84a92030fdbfec2a9dd8c85496](https://i.gyazo.com/70cfad84a92030fdbfec2a9dd8c85496.gif)](https://gyazo.com/70cfad84a92030fdbfec2a9dd8c85496)

## Series Properties


<img src="images/esp2.png" width="300px"/>

Almost all the controllers are obvious. Here, only a few stuff should be described.

* The checkboxes '=Line' underneath the color control and stepper in 'Marker' means whether or not the color and thickness conform to that of line, respectively. Hence, uncheck them if you want to set these properties of marker independently of line.

* 'Reload' is to reload data from the associated source file, with the main purpose to monitor the progress of a time-taking simulation that progressively logs a result into the file.
  * Reloading is not undoable.


## Coordinates

<img src="images/esp3.png" width="300px"/>


This panel has two purposes, that is,
* assigning an axis (primary/secondary) to a series
* assigning a role to each constituent column.



## Advanced Plot Parameters

<img src="images/esp4.png" width="300px"/>


This panel gathers various parameters for advanced plot styles
such as color/bubble charts.
Basically, the parameters here are applied to the entire chart,
and not series-wise controllable.
