## Viewport

<img src="images/ca3.png" width="300px"/>

* The first two boxes show the min/max values of the displayed range, respectively. For log scale, these values mean exponents.
For example, '-2' to '2' means that the range
is from 0.01 to 100.
  * These boxes also accept datetime values such as '2017/1/12 10:00:00', which are then converted into the elapsed second from the epoch 1970/1/1.

* The text box next to '⊿' (the one given 'auto' in default) controls the major tick interval. Only positive numbers are thus accepted.
  * This filed also supports time delta symbols. For example, ``6H`` means six hours.
  * The full list of available symbols are:
    * ``S`` represents second
    * ``m`` or ``T`` represent minute
    * ``H`` represents hour
    * ``D`` represents day
    * ``M`` represents month
    * ``Y`` represents year

* The last stepper controls how many minor ticks are placed between two major ticks.

## Axis

<img src="images/ca3-2.png" width="300px"/>

* As for the number format, you can control it with the following symbols and optional parameters inside ``{}``. Also refer to the examples that pops up by clicking the arrow icon.
  * ``%f``: normal format. You can specify the number of fractional digits in ``{}``, e.g., ``%f{3}``. If omitted, the number of fractional digits is automatically determined from the plotted data.
  * ``%e``: exponential format. The same rule for fractional digits applies.
  * ``%t``: datetime format. The optional parameter in ``{}`` details the format, .e.g., ``%t{yyyy-MM-dd HH:mm:ss}``, ``%t{yy-M-d}``, or ``%t{H:m}``.
  * ``%s``: display string data (which are fetched from the topmost visible series.)


## Title and legend

<img src="images/ca4.png" width="300px"/>

The sky-blue region indicates the relative position of the legend box. Drag the white miniature box to customize the actual legend position.


## Grid and background


<img src="images/ca5.png" width="300px"/>

Maybe there is no need of particular explanation.


## Chart size

The size of the chart is equal to that of the main window.
You can change it from 'Size setup' dialog.

![screen shot](images/ca1.png)

## Batch control of appearance

Basically, Super-Mjograph intends you to control appearance parameters (such as fonts) via GUI. However, it also offers a text-based manipulation for a prompt batch control of parameters. This feature enables to create your own appearance template.

* 'Appearance' dialog manages almost all the parameters
associated with the appearance of the chart.
Edit this list as you like and hit 'Apply'.


* Only one set of parameters can be stored as a default setting.
If you want to manage different sets, manually save the whole text into a file, and manually paste it form that file.



![screen shot](images/ca2.png)
