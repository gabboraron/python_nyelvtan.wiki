![matplotlib logo](https://matplotlib.org/3.3.0/_static/logo2_compressed.svg)
Installálás: `pip install matplotlib` `conda install matplotlib` ubuntun kelleni fog még a `apt-get install python-tk`

> Hivatalos doksi: https://matplotlib.org/

```Python
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

x = np.linspace(0,10,20)
```
Lehetőségek:
* `plt.plot(x)` kirajzolja az adatokat
* `plt.plot(x, label="mylabel")`
  `plt.legend()` -  kirajzolja az adatokat és mellé a muatótt is
* `plt.subplot(row,column,nrofgraph)` egymás mellét több adatot szeretnénk kirajzolni
  * `plt.tight_layout()` a több egymás melletti rajzot tagoljuk