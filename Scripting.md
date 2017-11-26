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
``fig_id``: _integer_ 0 or 1 to 1023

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
``fig_id``: _integer_ -1, 0, or 1 to 1023  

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


## Simple example

```python:sample
import supermjo as mjo
import numpy as np

x = np.random.randn(100)
mjo.plot(x)
```
