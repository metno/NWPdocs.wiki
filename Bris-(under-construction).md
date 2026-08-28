## !!! This page is under construction !!!

[Overview](#overview)<br>
[Available data streams](#available-data-streams)<br>
[Domains](#domains)<br>
[Files](#files)<br>
[Parameters](#parameters)<br>
[Known data issues](#known-data-issues)<br>
[References](#references)<br>
[More information](#more-information)<br>

## Overview

Bris is MET Norway's data-driven weather model. It is a global model, with a high-resolution (2.5 km) grid over the Nordic and Norwegian Arctic regions. Bris provides an ensemble of forecasts 10 days into the future, at hourly resolution.

## Available data streams

Data from Bris is available in real-time and in our archive. The **real-time stream** contains the most recently produced (last 3 days) forecasts. Data in this folder is produced redundantly in two separate datahalls to ensure high availability.

At the moment, we have not set up archiving of operational runs. We have plans to rerun Bris in the past. THese will be available in the **rerun archive**.

The various data streams are summarized as follows:

* **Bris operational real-time**:
    * Availability: last 3 days
    * Forecasts runs every 3 hours
* **Bris rerun archive**:
    * Not available yet
    * Planned availability: 2020.02.01 - now
    * Forecasts available at 00Z, 06Z, 12Z, and 18Z.

## Domains

Bris is run for two domains: Nordic (same as the MEPS domain) and Arctic (same as the AROME Arctic domain).

## Files

The files are available through [https://thredds.met.no/thredds/metno.html](https://thredds.met.no/thredds/metno.html) under the folder called **Other forecasts/Bris**. See the [Data access](Data-access) page for information on how to download data.

Operational stream

| Filename | Description |
|---------|-----------|
| `bris_nordic_latest/bris_det_2_5km_{domain}_{timestamp}.nc` | Deterministic 1h |
| `bris_nordic_latest/bris_ens_2_5km_{domain}_{timestamp}.nc` | Ensemble file 1h |
| `bris_nordic_latest/bris_ens_2_5km_6h_{domain}_{timestamp}.nc` | Ensemble file 6h |

where timestamp = {year}{month}{day}T{hour}Z (UTC or Zulu Time Zone), e.g. 20200601T12Z; Year is a 4-digit number (e.g. 2022); month  is a 2-digit number (e.g. 02 for February); and day is a 2-digit number, and domain is one of "nordic" or "arctic".

An example of a HTTPS URL is: https://thredds.met.no/thredds/fileServer/bris_nordic_latest/bris_det_2_5km_nordic_20200601T12Z.nc. An example OpenDAP URL is: https://thredds.met.no/thredds/dodsC/bris_nordic_latest/bris_det_2_5km_nordic_20200601T12Z.nc.

## Parameters

## Known data issues

## Reference

E. M. Nordhagen, H. H. Haugen, A. F. S. Salihi, M. S. Ingstad, T. N. Nipen, I. A. Seierstad, I.-L. Frogner, M. C. A. Clare, S. Lang, M. Chantry, P. Dueben, and J. Kristiansen, 2025: High-Resolution Probabilistic Data-Driven Weather Modeling with a Stretched Grid. Preprint on arXiv, arXiv:2511.23043

## More information

You may find more information in the [open issues](https://github.com/metno/NWPdocs/issues) or [closed issues](https://github.com/metno/NWPdocs/issues?q=is%3Aissue+is%3Aclosed). If you want to contact us for something related to the dataset, we encourage you to open an [issue](https://github.com/metno/NWPdocs/issues). If you have any questions regarding the Bris datasets please use this email address:  bris[at]met[dot]no.