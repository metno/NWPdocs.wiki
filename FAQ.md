
## Archiving policy explained

## Fimex: what is it?

Link to [Fimex Homepage](https://wiki.met.no/fimex/start)

## [Model level height: how to calculate?](https://github.com/metno/NWPdocs/wiki/Calculating-model-level-height)

## Wind direction obtained from x y wind

In the files you might find wind vectors such as **x_wind_10m**, **y_wind_10m**, but you need wind direction. The following [python script](https://github.com/metno/NWPdocs/wiki/Wind-direction-obtained-from-x-y-wind:-python-code) calculates the local grid rotation (alpha) which may be used to calculate the wind direction.

## What data do I want?

First, [determine your data source](https://github.com/metno/NWPdocs/wiki/FAQ#which-product-is-right-for-me): [MEPS](https://github.com/metno/NWPdocs/wiki/MEPS), [Arome-Arctic](https://github.com/metno/NWPdocs/wiki/AROME-Arctic) or [post-processed](https://github.com/metno/NWPdocs/wiki/Post-processed-products). Then, take a look at the available variables and see if any of them matches your purposes.

## What is an ensemble?

Ensemble forecasting is a method used in or within numerical weather prediction. Instead of making a single forecast of the most likely weather, a set (or ensemble) of forecasts is produced. This set of forecasts aims to give an indication of the range of possible future states of the atmosphere [Wikipedia]. MEPS is an ensemble prediction system for the Nordics.

## [Which product is right for me?](https://github.com/metno/NWPdocs/wiki#which-product-is-right-for-me)

## Why does MEPS not allow whole file downloading on thredds?

The files are too big. Please extract subsets, e.g. as in this [2D example](https://github.com/metno/NWPdocs/wiki/Python#retrieving-a-2d-slice).

