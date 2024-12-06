# Prerequisites

* Choose between multiple [EPEXSpot](https://github.com/mampfes/ha_epex_spot) sources.

# Installation

* Follow [installation guide](https://github.com/mampfes/ha_epex_spot#installation) by the developers.
  * Net market price is the price you have to pay at the end, including taxes, surcharges and VAT.
    * The net market price will be calculated as follows:<br>`Net Price` = `Market Price` + `Surcharges` + `Tax`

EPEX Spot electricity price forecasts by the usage of [EPEXSpot integration](https://github.com/mampfes/ha_epex_spot).

This custom component adds electricity prices from the European Power EXchange ( [EPEX Spot](https://www.epexspot.com/en/about) ) into HA.
It covers the following countries at this time:

|Country|Market area|[Awattar (de)](https://energy.tado.com/services/api)|[Energyforecast](https://www.energyforecast.de/api-docs/index.html)|[EPEX Spot Web Scraper](https://www.epexspot.com/en/market-results)|[SMARD.de](https://www.smard.de/home)|[smartENERGY.at](https://www.smartenergy.at/api-schnittstellen)|[Tibber](https://developer.tibber.com/explorer)|
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|
|Austria|AT|X||X|X|X|
|Belgium|BE|||X|X|
|Czech Republic|CZ||||X|
|Denmark|DK1|||X|X|
||DK2|||X|X|
|Finnland|FI|||X|
|France|FR|||X|X|
|Germany|DE-LU|X|X|X|X||X|
|Luxemburg|DE-LU|X|X|X|X|
|Hungary|HU||||X|
|Italy (North)|IT (North)||||X|
|Netherland|NL|||X|X||X|
|Norway|NO1|||X|||X|
||NO2|||X|X||X|
||NO3|||X|||X|
||NO4|||X|||X|
||NO5|||X|||X|
|Poland|PL|||X|X|
|Slovenia|SI||||X|
|Sweden|SE1|||X|||X|
||SE2|||X|||X|
||SE3|||X|||X|
||SE4|||X|||X|
|Switzerland|CH|||X|X|
|United Kingdom (Great Britain)|GB|||X|
||GB-30|||X|