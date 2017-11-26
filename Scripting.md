# Apple script interface

Super-Mjograph has an AppleScript interface with which
you can automate importing data from other programs.
We intend that this AppleScript interface is utilized as a proxy
to another language. In what follows, we describe a python interface.

![system](images/scripting1.png)

# supermjo-py

[supermjo-py](https://github.com/moykeen/supermjo-py) is a spin-off project available in MIT license.
Follow the instruction there for installation.
Here we document the API.

## Simple example

```python:sample
import supermjo as mjo
import numpy as np

x = np.random.randn(100)
mjo.plot(x)
```
