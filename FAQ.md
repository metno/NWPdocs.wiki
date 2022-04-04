
## Archiving policy explained

## Fimex: what is it?

Link to [Fimex Homepage](https://wiki.met.no/fimex/start)

## [Model level height: how to calculate?](https://github.com/metno/NWPdocs/wiki/Calculating-model-level-height)


## Wind direction obtained from x y wind

In the files you might find wind vectors such as **x_wind_10m**, **y_wind_10m**, but you need wind direction. The following python script calculates the local grid rotation (alpha) which may be used to calculate the wind direction.

```python
    from netCDF4 import Dataset as NetCDFFile
    import math
    #******************************************************************************
    # This routine calculates the local grid rotation (alpha) from input file, 
    # and writes to a separate output file.
    # Formula:
    #   alpha = atan2(dlatykm,dlonykm)*180/pi - 90)
    #
    # Wind direction relative to Earth (wdir) may later be calculated as follows:
    #   wdir = alpha + 90-atan2(v,u)
    # where u and v are model wind relative to model grid
    #
    #******************************************************************************

    # In and outfiles
    #url = "https://thredds.met.no/thredds/dodsC/meps25files/meps_det_extracted_2_5km_latest.nc"
    infile = "https://thredds.met.no/thredds/dodsC/meps25epsarchive/"+\
             "2016/11/29/meps_subset_2_5km_20161129T00Z.nc"
    outfile = "alpha.nc"

    def distance(origin, destination):
        """
        (Source: https://stackoverflow.com/questions/19412462/
                 getting-distance-between-two-points-based-on-latitude-longitude)

        Calculate the Haversine distance.

        Parameters
        ----------
        origin : tuple of float
            (lat, long)
        destination : tuple of float
            (lat, long)

        Returns
        -------
        distance_in_km : float

        Examples
        --------
        >>> origin = (48.1372, 11.5756)  # Munich
        >>> destination = (52.5186, 13.4083)  # Berlin
        >>> round(distance(origin, destination), 1)
        504.2
        """
        lat1, lon1 = origin
        lat2, lon2 = destination
        radius = 6371  # km

        dlat = math.radians(lat2 - lat1)
        dlon = math.radians(lon2 - lon1)
        a = (math.sin(dlat / 2) * math.sin(dlat / 2) +
             math.cos(math.radians(lat1)) * math.cos(math.radians(lat2)) *
             math.sin(dlon / 2) * math.sin(dlon / 2))
        c = 2 * math.atan2(math.sqrt(a), math.sqrt(1 - a))
        d = radius * c

        return d

    #*****************************************************************************

    nc = NetCDFFile(infile)       

    # Variables 
    xx = nc.variables['x'][:]
    yy = nc.variables['y'][:]
    lat = nc.variables['latitude'][:]
    lon = nc.variables['longitude'][:]
    alpha=lat #Target matrix

    for j in range(0,yy.size-1):
        for i in range(0,xx.size-1):
            # Prevent out of bounds
            if j==yy.size-1:
                j1=j-1; j2=j
            else:
                j1=j; j2=j+1
            if i==xx.size-1:
                i1=i-1; i2=i
            else:
                i1=i; i2=i+1

            dlatykm=distance([lat[j1,i1],lon[j1,i1]],[lat[j2,i1],lon[j1,i1]])
            dlonykm=distance([lat[j1,i1],lon[j1,i1]],[lat[j1,i1],lon[j2,i1]])

            alpha[j,i]=math.atan2(dlatykm,dlonykm)*180/math.pi - 90

    # Make NetCDF file
    rg = NetCDFFile(outfile, "w", format="NETCDF4")
    x=rg.createDimension("x",xx.size)
    y=rg.createDimension("y",yy.size)
    alph=rg.createVariable("alpha","f4",("y","x"))
    alph[:]=alpha
    rg.close()
```
## What data do I want?

First, [determine your data source](https://github.com/metno/NWPdocs/wiki/FAQ#which-product-is-right-for-me): [MEPS](https://github.com/metno/NWPdocs/wiki/MEPS), [Arome-Arctic](https://github.com/metno/NWPdocs/wiki/AROME-Arctic) or [post-processed](https://github.com/metno/NWPdocs/wiki/Post-processed-products). Then, take a look at the available variables and see if any of them matches your purposes.

## What is an ensemble?

Ensemble forecasting is a method used in or within numerical weather prediction. Instead of making a single forecast of the most likely weather, a set (or ensemble) of forecasts is produced. This set of forecasts aims to give an indication of the range of possible future states of the atmosphere [Wikipedia]. MEPS is an ensemble prediction system for the Nordics.

## [Which product is right for me?](https://github.com/metno/NWPdocs/wiki#which-product-is-right-for-me)

## Why does MEPS not allow whole file downloading on thredds?

The files are too big. Please extract subsets, e.g. as in this [2D example](https://github.com/metno/NWPdocs/wiki/Python#retrieving-a-2d-slice).

