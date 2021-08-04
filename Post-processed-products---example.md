Here is an example in python of how to extract weather data from the MET Nordic Analysis dataset.


## Prerequisites

In this example, you need the following packages:
```bash
pip install numpy netCDF4 matplotlib
```

## Loading the data

First, find the correct file for the time you are interested (checkout [files](https://github.com/metno/NWPdocs/wiki/Post-processed-files) and [data access](https://github.com/metno/NWPdocs/wiki/Data-access) for more information):

```python
import numpy as np
import netCDF4

filename = "https://thredds.met.no/thredds/dodsC/metpparchive/2021/08/01/met_analysis_1_0km_nordic_20210801T12Z.nc"
file = netCDF4.Dataset(filename)
```

