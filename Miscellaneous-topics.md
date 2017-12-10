## Rendering priority

One unique feature of Super-Mjograph is the switch 'Rendering priority' placed on the top-right corner.
Normally, keep it on the default state 'Quality'. Another state 'Speed' is useful when handling big data such as raw audio waveform. Technically, rendering in this mode is implemented with open-GL which is thus very fast.
The following limitations are, however, imposed:
* Plot style is limited to standard (line and markers)
* Only solid style is available for the line style
* Only circle is available for the marker shape

![screen shot](images/misc1.png)

### Improve rendering performance on Retina display

Retina incurs rendering burden, since every pixel is just doubled.
If you usually work with large datasets, it's better to turn it off.
Open the information widget of SuperMjograph.app (Ctrl-I in Finder),
and check 'Open in Low Resolution' as shown below.

<img src="images/misc5.png" width="300px"/>


## Math symbols

You can write Latex formula wherever normal texts are put, e.g., in the axis label, legend, and even in text annotation objects.
As opposed to previous mjograph which requires your owrn Latex installation, Super-Mjograph has a built-in Latex compilation engine.
You can therefore enjoy this functionality without suffering from complicated Latex installation.

![screen shot](images/misc2.png)

* To input a formula, just start typing with ``$`` (no closing ``$`` is required).
<img src="images/misc3.png" width="300px"/>

* You cannot put together a normal text. For example, ``SNR $\gamma_b`` is invalid. A simple work-around is to use ``\text{}`` or ``\textsf{}``. For example, ``$\textsf{SNR } \gamma_b``

* In default, formula style is inline. Use ``\displaystyle`` where appropriate.


## Plot functions

Although the main purpose of Super-Mjograph is to plot numerical data,
it also offers minimal functionality to plot formulas.
The 'fx' icon in the toolbar shows the following dialog to edit a function.


![screen shot](images/misc4.png)
