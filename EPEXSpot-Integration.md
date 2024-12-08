# Prerequisites

* Choose between multiple [EPEXSpot](https://github.com/mampfes/ha_epex_spot) sources.

# Installation

* Follow [installation guide](https://github.com/mampfes/ha_epex_spot#installation) by the developers.
  * Net market price is the price you have to pay at the end, including taxes, surcharges and VAT.
    * The net market price will be calculated as follows:<br>`Net Price` = `Market Price` + `Surcharges` + `Tax`

EPEX Spot electricity price forecasts by the usage of [EPEXSpot integration](https://github.com/mampfes/ha_epex_spot)
This custom component adds electricity prices from the European Power EXchange ( [EPEX Spot](https://www.epexspot.com/en/about) ) into HA.
It covers the following countries at this time:

|Country|Market area|[Awattar (de)](https://energy.tado.com/services/api)|[EPEX Spot Web Scraper](https://www.epexspot.com/en/market-results)|[SMARD.de](https://www.smard.de/home)|[smartENERGY.at](https://www.smartenergy.at/api-schnittstellen)|[Tibber](https://developer.tibber.com/explorer)|[energy-charts.info](https://api.energy-charts.info/)|
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|
|Austria|AT|X|X|X|X||X|
|Belgium|BE||X|X|||X|
|Bulgaria|BG||||||X|
|Switzerland|CH||X|X|||X|
|Czech Republic|CZ|||X|||X|
|Germany, Luxemburg|DE-LU|X|X|X||X|X|
|Denmark|DK1||X|X|||X|
||DK2||X|X|||X|
|Estionia|EE||||||X|
|Spain|ES||||||X|
|Finnland|FI||X||||X|
|France|FR||X|X|||X|
|Greece|GR||||||X|
|Croatia|HR||||||X|
|Hungary|HU|||X|||X|
|Italy Calabria|IT-Calabria||||||X|
|Italy Centre North|IT-Centre-North||||||X|
|Italy Centre South|IT-Centre-South||||||X|
|Italy North|IT-North|||X|||X|
|Italy Sardinia Corsica AC|IT-SACOAC||||||X| 
|Italy Sardinia Corsica DC|IT-SACODC||||||X|
|Italy Sardinia|IT-Sardinia||||||X|
|Italy Sicily|IT-Sicily||||||X|
|Italy South|IT-South||||||X|
|Lithuania|LT||||||X|
|Latvia|LV||||||X|
|Montenegro|ME||||||X|
|Netherland|NL||X|X||X|X|
|Norway|NO1||X|||X|X|
||NO2||X|X||X|X|
||NO3||X|||X|X|
||NO4||X|||X|X|
||NO5||X|||X|X|
|Norway North Sea Link|NO2NSL||||||X|
|Poland|PL||X|X|||X|
|Portugal|PT||||||X|
|Romania|RO||||||X|
|Serbia|RS||||||X|
|Sweden|SE1||X|||X|X|
||SE2||X|||X|X|
||SE3||X|||X|X|
||SE4||X|||X|X|
|Slovenia|SI|||X|||X|
|Slovakia|SK||||||X|
|United Kingdom (Great Britain)|GB||X|
||GB-30||X|