# Prerequisites

EPEX Spot electricity price forecasts by the usage of [EPEXSpot integration](https://github.com/mampfes/ha_epex_spot)
This custom component adds electricity prices from the European Power EXchange ( [EPEX Spot](https://www.epexspot.com/en/about) ) into HA.

It covers the following countries at this time:

|<sub><sup>Country|<sub><sup>Market area|<sub><sup>[Awattar (de)](https://energy.tado.com/services/api)|<sub><sup>[EPEX Spot Web Scraper](https://www.epexspot.com/en/market-results)|<sub><sup>[SMARD.de](https://www.smard.de/home)|<sub><sup>[smartENERGY.at](https://www.smartenergy.at/api-schnittstellen)|<sub><sup>[Tibber](https://developer.tibber.com/explorer)|<sub><sup>[energy-charts.info](https://api.energy-charts.info/)|
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|
|<sub><sup>Austria|<sub><sup>AT|<sub><sup>X|<sub><sup>X|<sub><sup>X|<sub><sup>X||<sub><sup>X|
|<sub><sup>Belgium|<sub><sup>BE||<sub><sup>X|<sub><sup>X|||<sub><sup>X|
|<sub><sup>Bulgaria|<sub><sup>BG||||||<sub><sup>X|
|<sub><sup>Switzerland|<sub><sup>CH||<sub><sup>X|<sub><sup>X|||<sub><sup>X|
|<sub><sup>Czech Republic|<sub><sup>CZ|||<sub><sup>X|||<sub><sup>X|
|<sub><sup>Germany, Luxemburg|<sub><sup>DE-LU|<sub><sup>X|<sub><sup>X|<sub><sup>X||<sub><sup>X|<sub><sup>X|
|<sub><sup>Denmark|<sub><sup>DK1||<sub><sup>X|<sub><sup>X|||<sub><sup>X|
||<sub><sup>DK2||<sub><sup>X|<sub><sup>X|||<sub><sup>X|
|<sub><sup>Estionia|<sub><sup>EE||||||<sub><sup>X|
|<sub><sup>Spain|<sub><sup>ES||||||<sub><sup>X|
|<sub><sup>Finnland|<sub><sup>FI||<sub><sup>X||||<sub><sup>X|
|<sub><sup>France|<sub><sup>FR||<sub><sup>X|<sub><sup>X|||<sub><sup>X|
|<sub><sup>Greece|<sub><sup>GR||||||<sub><sup>X|
|<sub><sup>Croatia|<sub><sup>HR||||||<sub><sup>X|
|<sub><sup>Hungary|<sub><sup>HU|||<sub><sup>X|||<sub><sup>X|
|<sub><sup>Italy Calabria|<sub><sup>IT-Calabria||||||<sub><sup>X|
|<sub><sup>Italy Centre North|<sub><sup>IT-Centre-North||||||<sub><sup>X|
|<sub><sup>Italy Centre South|<sub><sup>IT-Centre-South||||||<sub><sup>X|
|<sub><sup>Italy North|<sub><sup>IT-North|||<sub><sup>X|||<sub><sup>X|
|<sub><sup>Italy Sardinia Corsica AC|<sub><sup>IT-SACOAC||||||<sub><sup>X| 
|<sub><sup>Italy Sardinia Corsica DC|<sub><sup>IT-SACODC||||||<sub><sup>X|
|<sub><sup>Italy Sardinia|<sub><sup>IT-Sardinia||||||<sub><sup>X|
|<sub><sup>Italy Sicily|<sub><sup>IT-Sicily||||||<sub><sup>X|
|<sub><sup>Italy South|<sub><sup>IT-South||||||<sub><sup>X|
|<sub><sup>Lithuania|<sub><sup>LT||||||<sub><sup>X|
|<sub><sup>Latvia|<sub><sup>LV||||||<sub><sup>X|
|<sub><sup>Montenegro|<sub><sup>ME||||||<sub><sup>X|
|<sub><sup>Netherland|<sub><sup>NL||<sub><sup>X|<sub><sup>X||<sub><sup>X|<sub><sup>X|
|<sub><sup>Norway|<sub><sup>NO1||<sub><sup>X|||<sub><sup>X|<sub><sup>X|
||<sub><sup>NO2||<sub><sup>X|<sub><sup>X||<sub><sup>X|<sub><sup>X|
||<sub><sup>NO3||<sub><sup>X|||<sub><sup>X|<sub><sup>X|
||<sub><sup>NO4||<sub><sup>X|||<sub><sup>X|<sub><sup>X|
||<sub><sup>NO5||<sub><sup>X|||<sub><sup>X|<sub><sup>X|
|<sub><sup>Norway North Sea Link|<sub><sup>NO2NSL||||||<sub><sup>X|
|<sub><sup>Poland|<sub><sup>PL||<sub><sup>X|<sub><sup>X|||<sub><sup>X|
|<sub><sup>Portugal|<sub><sup>PT||||||<sub><sup>X|
|<sub><sup>Romania|<sub><sup>RO||||||<sub><sup>X|
|<sub><sup>Serbia|<sub><sup>RS||||||<sub><sup>X|
|<sub><sup>Sweden|<sub><sup>SE1||<sub><sup>X|||<sub><sup>X|<sub><sup>X|
||<sub><sup>SE2||<sub><sup>X|||<sub><sup>X|<sub><sup>X|
||<sub><sup>SE3||<sub><sup>X|||<sub><sup>X|<sub><sup>X|
||<sub><sup>SE4||<sub><sup>X|||<sub><sup>X|<sub><sup>X|
|<sub><sup>Slovenia|<sub><sup>SI|||<sub><sup>X|||<sub><sup>X|
|<sub><sup>Slovakia|<sub><sup>SK||||||<sub><sup>X|
|<sub><sup>United Kingdom (Great Britain)|<sub><sup>GB||<sub><sup>X|
||<sub><sup>GB-30||<sub><sup>X|

* Choose between multiple [EPEXSpot](https://github.com/mampfes/ha_epex_spot) sources.

# Installation

* Follow [installation guide](https://github.com/mampfes/ha_epex_spot#installation) by the developers.
  * Net market price is the price you have to pay at the end, including taxes, surcharges and VAT.
    * The net market price will be calculated as follows:<br>`Net Price` = `Market Price` + `Surcharges` + `Tax`
