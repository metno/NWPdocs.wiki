## !!! This page is under construction !!!

[Overview](#overview)<br>
[Available data streams](#available-data-streams)<br>
[Files](#files)<br>
[Parameters](#parameters)<br>
[Known data issues](#known-data-issues)<br>
[References](#references)<br>
[More information](#more-information)<br>

## Overview

## Available data streams

Data from Bris is available in real-time and in our archive. The **real-time stream** contains the most recently produced (last 3 days) forecasts. Data in this folder is produced redundantly in two separate datahalls to ensure high availability.

Operationally produced data are archived, called the **operational archive**. 
Additionally, we occasionally rerun our system back in time in order to create an updated archive of historical forecasts, called the **rerun archive**. The model used is consistent throughout such a rerun.

The latest rerun is **Version 1**. This was released in August 2026 (TODO) covering the time period 2020.02.01T00Z - 2025.10.31T23Z. This archive can be combined with the operational archive to form a continuous time series from 2020.02.01 to the current time. For the time period where there is an overlap in operational and rerun archives, you should preferentially use the data from the latest rerun archive, since these will potentially have been produced using newer and better methods.

We aim to release new reruns in the future when the Bris model changes significantly. Note that the current operational forecasts is not guaranteed to be the same model as the latest rerun archive. As of the present date (12th January 2026) the present operational archive is closer aligned with methods used in v4. We generally operationalize new improved methods soon after they are ready, such that users of the operational forecasts (e.g. Yr) always receive the best forecasts we can make.


The various data streams are summarized as follows:

* **Bris operational real-time**:
    * Availability: last 3 days
    * Forecasts runs every 3 hours
* **Bris rerun archive**:
    * Availability: 2018.03.01 - now
    * Forecasts available at 00Z, 06Z, 12Z, and 18Z.

## Files

The files are available through [https://thredds.met.no/thredds/metno.html](https://thredds.met.no/thredds/metno.html) under the folder called **MET post-processed products**. See the [Data access](Data-access) page for information on how to download data.

| Stream | Filenames |
|---------|-----------|
| Operational real-time | `metpplatest/met_analysis_1_0km_nordic_{timestamp}.nc`<br>`metpplatest/met_forecast_1_0km_nordic_{timestamp}.nc` <br> `metpplatest/met_analysis_1_0km_nordic_latest.nc` <br> `metpplatest/met_forecast_1_0km_nordic_latest.nc` |
| Operational archive | `metpparchive/{year}/{month}/{day}/met_analysis_1_0km_nordic_{timestamp}.nc` <br> `metpparchive/{year}/{month}/{day}/met_forecast_1_0km_nordic_{timestamp}.nc` |
| Rerun archive version 4  | `metpparchivev4/{year}/{month}/{day}/met_analysis_1_0km_nordic_{timestamp}.nc` <br> `metpparchivev4/{year}/{month}/{day}/met_forecast_1_0km_nordic_{timestamp}.nc` |


where timestamp = {year}{month}{day}T{hour}Z (UTC or Zulu Time Zone), e.g. 20200601T12Z; Year is a 4-digit number (e.g. 2022); month  is a 2-digit number (e.g. 02 for February); and day is a 2-digit number. Files ending in `_latest.nc` always point to the most recently produced files.

An example of a HTTPS URL is: https://thredds.met.no/thredds/fileServer/metpparchive/2020/06/01/met_analysis_1_0km_nordic_20200601T12Z.nc. An example OpenDAP URL is: https://thredds.met.no/thredds/dodsC/metpparchive/2020/06/01/met_analysis_1_0km_nordic_20200601T12Z.nc.

$NOTE$ Our archiving system may occasionally undergo planned maintenance or experience temporary outages. If you are unable to find the files as described above, please check the [system status](https://status.met.no/).

## Parameters

## Known data issues

## Reference

## More information
