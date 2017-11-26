# Apple script interface

Super-Mjograph has an AppleScript interface with which
you can automate importing data from other programs.
We intend that this AppleScript interface is utilized as a proxy
to other languages. In what follows, we describe a python interface.

![system](images/scripting1.png)

# supermjo-py

[supermjo-py](https://github.com/moykeen/supermjo-py) is a spin-off project available in MIT license.
Follow the instruction there for installation.
Here we document the API.

Generally, API is like Matplotlib or MATLAB.
The module consists of only a few functions as listed below.
* ``figure``
* ``close``
* ``clear``
* ``plot``

---
### figure

##### definition
``figure(fig_id=0)``

Open a new figure window, or bring to front an existing figure if the one with the given ID exists. If ``fig_id`` is zero or not specified, a new figure with an automatically assigned figure ID is going to open.


##### arguments
``fig_id``: _integer_ of 0 or 1 to 1023

##### returns
Nothing


---
### close

##### definition
``close(fig_id=0)``

Close a figure window. If the ``fig_id`` is zero or not specified,
the frontmost window is going to be closed.
If the ``fig_id`` is -1, all of the existing figures are going to be closed. Note that, upon the call of this function, no alert for saving a document pops up.


##### arguments
``fig_id``: _integer_ of -1, 0, or 1 to 1023  

##### returns
Nothing



---
### clear

##### definition
``clear()``

Clear all the series from the frontmost figure.

##### arguments
Nothing

##### returns
Nothing



---
### plot

##### definition
``plot(x, y=None, single_series=False, **param_dict)``

Plot the given data in the frontmost figure.
This function plays the central role and is smartly
responsive with respect to the structure of the given array.


##### arguments
* ``x, y``: _array-like_, specifically, ``list``, ``numpy.ndarray``, ``pandas.DataFrame``, or ``pandas.Series``.
  * If only ``x`` is given and ``single_series=False``, the columns of ``x`` are plotted as distinct series.
    * If ``x`` is ``list`` or ``numpy.ndarray``, they are plotted versus an automatically generated X sequence of 0, 1, 2, ...
    * If ``x`` is ``pandas.DataFrame`` or ``pandas.Series``, they are plotted versus the index of ``x``.
  * If only ``x`` is given and ``single_series=True``, ``x`` is treated as a single series having multiple columns.
  * If both ``x`` and ``y`` are given, it plots ``y`` versus ``x``, where ``x`` must be an 1-dim vector.


* ``param_dict`` is a placeholder for keyword arguments that support the followings. All of them are optional.
  * ``line``: (_bool or list of bools_) line visibility for each series
  * ``marker`` or ``mark``: (_bool or list of bools_) marker visibility
  * ``label``: (_string or list of strings_) label (i.e., legend text)
  * ``xcoord``: (_bool or list of bools_) True if each series is displayed on the primary X-axis. (False means the secondary X-axis)
  * ``ycoord``: (_bool or list of bools_) the same parameter for Y-axis.
  * ``color``: (_integer/string or list of integers/strings_) color for each series. A color can be specified by a number or string code as defined below.
  * ``shape``: (_integer/string or list of integers/strings_) shape used for the marker of each series. See the table below.  
  * ``dash``: (_integer/string or list of integers/strings_) line dash type for each series. See the table below.  
  * ``size``: (_integer or list of integers_) size (thickness) of line and marker, must be a natural number like 1, 2, ...
  * ``id``: (_integer or list of integers_) an arbitrary ID given to each series. See the examples below for specific usage.
  * ``style``: (_string or list of strings_) plot style for each series.
  * ``assignment``: (_dict_) specifies column assignment for advanced plot styles. If this parameter is given, ``single_series`` is automatically set True.
  * ``activation``: (_bool_) Setting this True lets Super-Mjograph get focused upon the completion of plot.


##### returns
Nothing

##### color list
| Color | Number | Code|
| ---   | ---    | --- |
| red   | 0    | ``'r'`` |
| blue   | 1    | ``'b'`` |  
| green   | 2    | ``'g'`` |
| purple  | 3    | ``'p'`` |
| orange   | 4    | ``'o'`` |
| cyan   | 5    | ``'c'`` |
| yellow   | 6    | ``'y'`` |
| brown   | 7    | ``'n'`` |
| magenta | 8 | ``'m'`` |
| grey  | 9    | ``'e'`` |

##### shape list
| Shape | Number | Code|
| ---   | ---    | --- |
| circle   | 0    | ``'o'`` |
| square   | 1    | ``'1'`` |
| up-triangle   | 2    | ``'^'`` |
| down-triangle   | 3    | ``'v'`` |
| diamond   | 4    | ``'d'`` |
| star   | 5    | ``'*'`` |
| x-mark   | 6    | ``'x'`` |
| cross   | 7    | ``'+'`` |


##### line dash list
| Type | Number | Code|
| ---   | ---    | --- |
| solid   | 0    | ``'-'`` |
| dotted   | 1    | ``'..'`` |
| dashed   | 2    | ``'--'`` |
| alternately dashed and dotted   | 3    | ``'-.'`` |
| dotted with interval  | 4    | ``'.. ..'`` |
| sparsely dashed   | 5    | ``'- -'`` |

---

## Examples using ``plot``

```python:sample
import supermjo as mjo
import numpy as np

x = np.random.randn(100)
mjo.plot(x)
```
