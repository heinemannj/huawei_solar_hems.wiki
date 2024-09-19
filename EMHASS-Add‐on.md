# Energy Management for Home Assistant (EMHASS)

## Introduction

[EMHASS](https://github.com/davidusb-geek/emhass) is a powerful energy management and optimization tool designed for residential households connected to Home Assistant (HA).

EMHASS uses a [Linear Programming](https://emhass.readthedocs.io/en/latest/lpems.html) approach to optimize energy usage while considering factors such as electricity prices, power generation from solar panels and energy storage from batteries.

<img alt="EMHASS" src="https://raw.githubusercontent.com/davidusb-geek/emhass/master/docs/images/ems_schema.png">


<br>With [EMHASS](https://github.com/davidusb-geek/emhass), households can define their [energy management objectives and constraints](https://emhass.readthedocs.io/en/latest/lpems.html#household-ems-with-lp), such as maximizing self-consumption and/or minimizing energy costs, and EMHASS will generate an [optimization plan](https://emhass.readthedocs.io/en/latest/lpems.html#the-emhass-optimizations) accordingly.

<img alt="EMHASS_optimization" src="https://emhass.readthedocs.io/en/latest/_images/optimization_graphics.png">


- [Home Assistant](https://www.home-assistant.io/) provides the platform for automation.
- Custom HA components (e.g. [Solcast](https://github.com/BJReplay/ha-solcast-solar), [EPEXSpot](https://github.com/mampfes/ha_epex_spot), [Sun2](https://github.com/pnbruckner/ha-sun2), [DWD Weather](https://github.com/FL550/dwd_weather), ...) integrate forecast data into HA.
- [Huawei Solar Integration](https://github.com/wlcrs/huawei_solar) exposes multiple services, allowing you to [actively control the amount of electricity exported to the grid](https://github.com/wlcrs/huawei_solar/wiki/Changing-Active-Power-Control) and [forcibly charge/discharge your battery](https://github.com/wlcrs/huawei_solar/wiki/Force-charge-discharge-battery).
- [Huawei Solar HEMS](https://github.com/heinemannj/huawei_solar_hems) (designed for the usage of [Huawei Solar Integration](https://github.com/wlcrs/huawei_solar)) assist you with a set of custom HA template sensors, automations and dashboards based on the 
- [EMHASS Optimization plan](#optimization-plan),

allowing households to create a **fully customized and optimized energy management solution**.

Overall, the integration of reliable forecast data, Huawei Solar HEMS, EMHASS and Home Assistant offers a comprehensive energy management solution including a [machine learning forecaster](https://emhass.readthedocs.io/en/latest/mlforecaster.html), a [machine learning regressor](https://emhass.readthedocs.io/en/latest/mlregressor.html) and an [deferrable load thermal model](https://emhass.readthedocs.io/en/latest/thermal_model.html) that provides significant cost savings, increased energy efficiency, and greater sustainability for households. By leveraging advanced energy management features and automation capabilities, households can achieve their energy management objectives while enjoying the benefits of more efficient and sustainable energy usage, including optimized EV charging schedules.


<img alt="EMHASS_deferrable_timewindow_evexample" src="https://emhass.readthedocs.io/en/latest/_images/deferrable_timewindow_evexample.png">


## Forecast data

[Huawei Solar HEMS](https://github.com/heinemannj/huawei_solar_hems) assist you

* to **collect** all required forecast data,
* to **adjust** them,
* to add the data as a list of values to an EMHASS **data dictionary**,
* to automate EMHASS **optimization calls**,
* to **pass** the data dictionary and all required optimization constraints

using the EMHASS runtimeparams option.

Used dictionary keys to [pass your customized forecast data at runtime](https://emhass.readthedocs.io/en/latest/intro.html#passing-other-data-at-runtime):

|Input|Output|Forecast data|Integration|
|:---|:---| ---|:---:|
|||<sub><sup>**Hourly Weather forecasts** by the usage of [DWD Weather integration](https://github.com/FL550/dwd_weather).<br>This custom component adds hourly weather data from Deutscher Wetterdienst ( [DWD](https://www.dwd.de/DE/Home/home_node.html) ) into HA.|<img alt="Deutscher Wetterdienst" src="https://brands.home-assistant.io/dwd_weather/logo.png" height="30px">|
|||<sub><sup>**Sunrise, Sunset and Solar Noon forecasts** by the usage of [ha-sun2 integration](https://github.com/pnbruckner/ha-sun2).<br>This custom component adds sensors that provide information about various sun related events into HA.<br>Additional info: [NOAA Solar Calculator](https://gml.noaa.gov/grad/solcalc/)|<img alt="Sun2" src="https://brands.home-assistant.io/sun2/logo.png" height="50px">|
|<sub><sup>pv_power_forecast||<sub><sup>**PV Solar forecasts** (in Watts) by the usage of [Solcast integration](https://github.com/BJReplay/ha-solcast-solar).<br>This custom component integrates the [Solcast Hobby PV Forecast API](https://solcast.com/free-rooftop-solar-forecasting) into HA.|<img alt="Solcast" src="https://brands.home-assistant.io/solcast_solar/logo.png" height="30px">|
|<sub><sup>load_cost_forecast||<sub><sup>**EPEXSpot electricity price forecasts** (in EUR/kWh) by the usage of [EPEXSpot integration](https://github.com/mampfes/ha_epex_spot).<br>This custom component adds electricity prices from the European Power EXchange ( [EPEXSpot](https://www.epexspot.com/en/about) ) into HA.|<img alt="EPEXSpot" src="https://brands.home-assistant.io/epex_spot/logo.png" height="30px">|
||<sub><sup>p_load_forecast|<sub><sup>**House load forecast** (in Watts) by the usage of the [EMHASS Add-on](https://github.com/davidusb-geek/emhass-add-on).|<img alt="EMHASS" src="https://raw.githubusercontent.com/davidusb-geek/emhass/master/docs/images/emhass_logo.png" height="30px">|
||<sub><sup>soc_batt_forecast|<sub><sup>**Batteries Status Of Charge (SOC) forecast** (in %) by the usage of the [EMHASS Add-on](https://github.com/davidusb-geek/emhass-add-on).|<img alt="EMHASS" src="https://raw.githubusercontent.com/davidusb-geek/emhass/master/docs/images/emhass_logo.png" height="30px">|
||<sub><sup>p_grid_forecast|<sub><sup>**Grid Import/Export forecast** (in Watts) by the usage of the [EMHASS Add-on](https://github.com/davidusb-geek/emhass-add-on).<br>Forecasted net power flow between your home and the grid.<br>A positive value indicates net export, while a negative value indicates net import.|<img alt="EMHASS" src="https://raw.githubusercontent.com/davidusb-geek/emhass/master/docs/images/emhass_logo.png" height="30px">|

<img alt="huawei_solar_hems_dashboard_2" src="https://github.com/heinemannj/huawei_solar_hems/raw/main/assets/dashboard-2.png">

For a complete list of [EMHASS computed variables and published data](https://emhass.readthedocs.io/en/latest/intro.html#computed-variables-and-published-data) please look at [EMHASS documentation](https://emhass.readthedocs.io/en/latest/index.html). 

## Optimization plan

<img alt="Sun2" src="https://brands.home-assistant.io/sun2/logo.png" align="left" height="50px">

The **prediction horizon** used by [Huawei Solar HEMS](https://github.com/heinemannj/huawei_solar_hems) **is following the sun** elevation by the usage of [Sun2 integration](https://github.com/pnbruckner/ha-sun2), **taking into account your specific location** parameters.

### Check points

|Key|Default|Elevation|Description|
|:---|:---:|:---:|:---|
|<sub><sup>Latitude|<sub><sup>HA location parameters||<sub><sup>The location's latitude (in degrees).|
|<sub><sup>Longitude|<sub><sup>HA location parameters||<sub><sup>The location's longitude (in degrees).|
|<sub><sup>Observer elevation|<sub><sup>HA location parameters||<sub><sup>What affects sunrise & sunset as defined [here](https://github.com/pnbruckner/ha-sun2#observer-elevation).|
|<sub><sup>Time zone|<sub><sup>HA location parameters||<sub><sup>The location's time zone (including [Daylight Saving Time](https://en.wikipedia.org/wiki/Daylight_Saving_Time) (DST).<br>(See the "TZ database name" column at http://en.wikipedia.org/wiki/List_of_tz_database_time_zones.)|
|<sub><sup>Season|||<sub><sup>What affects sunrise & sunset.<br>Additional info: [NOAA Solar Calculator](https://gml.noaa.gov/grad/solcalc/)|
|<sub><sup>Midnight|||<sub><sup>Midnight local time.<br>**Start of new optimization cycle**.|
|<sub><sup>Sunrise today||<sub><sup>0.833|<sub><sup>The time in the morning when the sun is 0.833 degrees below the horizon.<br>This is to account for refraction.|
|<sub><sup>PV excess start time today|<sub><sup>15|<sub><sup>15|<sub><sup>Todays time at elevation in direction rising.<br>**Start of Batteries charging** under normal conditions.|
|<sub><sup>Solar noon today||<sub><sup>Max|<sub><sup>The time when the sun is at its highest point.<br>**Batteries SOC target: 100%**|
|<sub><sup>Prediction end time today|<sub><sup>25|<sub><sup>25|<sub><sup>Todays time at elevation in direction setting.<br>**Batteries SOC target: 100%**|
|<sub><sup>PV excess end time today|<sub><sup>15|<sub><sup>15|<sub><sup>Todays time at elevation in direction setting.<br>**Start of Batteries discharging** under normal conditions.|
|<sub><sup>Sunset today||<sub><sup>0.833|<sub><sup>The time in the evening when the sun is 0.833 degrees below the horizon.<br>This is to account for refraction.|
|<sub><sup>Prediction end time tomorrow|<sub><sup>25|<sub><sup>25|<sub><sup>Tomorrows time at elevation in direction setting.**End of actual optimization cycle**.<br>**Batteries SOC target: 100%**|

```
# ########## Sun2 Integration ##########
#
# sun2-package.yaml
#
# - sensor.hems_sun_prediction_end
# - sensor.hems_sun_pv_excess_end
# - sensor.hems_sun_pv_excess_start
#
sun2:
  - unique_id: hems
    sensors:
      - unique_id: prediction_end
        time_at_elevation: 25
        direction: setting
        icon: mdi:weather-sunset-down
        name: Prediction end
      - unique_id: pv_excess_end
        time_at_elevation: 15
        direction: setting
        icon: mdi:weather-sunset-down
        name: PV excess end
      - unique_id: pv_excess_start
        time_at_elevation: 15
        direction: rising
        icon: mdi:weather-sunset-up
        name: PV excess start
```

### Dependencies

**Hourly** [EPEXSpot electricity price forecasts](https://github.com/mampfes/ha_epex_spot) **for the next day** are normally availiable every day **after ~13:00 CET**.

To enable an extended optimization cycle, the **current day's EPEXSpot forecasts will also be used for the next day until the next day's data is officially provided**. At first glance, this approach looks risky, but in reality, this quick and dirty workaround works well.

[Solcast integration](https://github.com/BJReplay/ha-solcast-solar) produce three solar PV generation estimates, broken down by **30 minute** and hourly **invervals** across the day, available for seven days:

- `central` or 50% or **most likely to occur** PV forecast (or the forecast)
- `10%` or 1 in 10 'worst case' PV forecast assuming more cloud coverage (forecast10)
- `90%` or 1 in 10 'best case' PV forecast assuming less cloud coverage (forecast90)

Definition of the **main data** entering [EMHASS Add-on](https://github.com/davidusb-geek/emhass-add-on):

* Use `sensor.inverter_input_power` ([Huawei Solar Integration](https://github.com/wlcrs/huawei_solar)) as the photovoltaic produced power sensor ([sensor_power_photovoltaics](https://emhass.readthedocs.io/en/latest/intro.html#configuration-and-installation)).<br><sub><sup>Note: **7 days of historical data must be available** within HA!
* Use `sensor.house_consumption_power` ([Huawei Solar HEMS](https://github.com/heinemannj/huawei_solar_hems)) as the household power consumption sensor **without any substraction of deferrable loads** ([sensor_power_load_no_var_loads](https://emhass.readthedocs.io/en/latest/intro.html#configuration-and-installation)).<br><sub><sup>Note: **7 days of historical data must be available** within HA!
* Use `sensor.batteries_state_of_capacity` ([Huawei Solar Integration](https://github.com/wlcrs/huawei_solar)) as the sensor for the current Battieries SOC used by the optimization plan.
* Use `sensor.epex_spot_data_net_price` ([EPEXSpot integration](https://github.com/mampfes/ha_epex_spot)) as the sensor for the current EPEXSpot price used by the optimization plan.
* Use `sensor.emhass_forecast_data` ([Huawei Solar HEMS](https://github.com/heinemannj/huawei_solar_hems)) as the sensor for [pv_power_forecast](https://emhass.readthedocs.io/en/latest/forecasts.html#passing-your-own-forecast-data) (attribute='p_pv_forecast') and [load_cost_forecast](https://emhass.readthedocs.io/en/latest/forecasts.html#passing-your-own-forecast-data) (attribute='epexspot_price_eur_per_kwh') used by the optimization plan.
* Use `sensor.emhass_prediction_horizon` ([Huawei Solar HEMS](https://github.com/heinemannj/huawei_solar_hems)) to calculate all required input for the decreasing prediction horizon used by the optimization plan.


### Setup

* Use Solcast's `central` estimate.
* Use EPEXSpot and Solcast forecasts **for today and tomorrow**.
* Use **30 minutes** [Optimization Time Step](#home-assistant-ha-integration).
* Use **NO** [Deferrable Load](#deferrable-load).
* Use [Machine Learning forecaster](https://emhass.readthedocs.io/en/latest/mlforecaster.html) to forecast the house load power ([a basic model fit](https://emhass.readthedocs.io/en/latest/mlforecaster.html#a-basic-model-fit) without training),
    * with at least **7 days** of historical **house load** data (but not more then 14 days).
* Perform a [Model Predictive Control (MPC) optimization](https://emhass.readthedocs.io/en/latest/lpems.html#model-predictive-control-mpc-optimization) by HA automation
  * **every minute** with [Prediction end time tomorrow](#optimization-plan) and related decreasing prediction horizon,
  * for **2 days** of forecasted data [delta_forecast_daily](#home-assistant-ha-integration),
  * with `mlforecaster` as [load forecast method](#home-assistant-ha-integration),
  * with **current BAT SOC** as BAT SOC init,
  * with **100% BAT SOC target** at the end of the optimization plan.

<img alt="huawei_solar_hems_dashboard_2" src="https://github.com/heinemannj/huawei_solar_hems/raw/main/assets/em_optimization_cycle.png">

sensor.emhass_prediction_horizon: [96 - 1]
```
state: 69
sun_rising_time_today: 2024-09-14 07:04:47.755736+02:00
sun_setting_time_today: 2024-09-14 19:49:57.332780+02:00
solar_noon_time_today: 2024-09-14 13:28:03+02:00
prediction_end_time_today: 2024-09-14 16:56:14.501027+02:00
prediction_end_time_tomorrow: 2024-09-15 16:53:28.169285+02:00
prediction_time_step: 30
prediction_elevation: 25
pv_excess_start_time_today: 2024-09-14 08:48:56.246871+02:00
pv_excess_start_elevation: 15
pv_excess_end_time_today: 2024-09-14 18:06:02.939180+02:00
pv_excess_end_elevation: 15
```

### Automation

```
automation:
  alias: EMHASS - naive mpc optim forecast
  description: EMHASS - naive mpc optimization - upto 48 hours forecast.
  trigger:
    - platform: time_pattern
      minutes: /1
      enabled: true
  action:
    - metadata: {}
      data: {}
      enabled: true
      continue_on_error: false
      response_variable: rest_response
      action: rest_command.emhass_naive_mpc_optim_forecast
    - if:
        - condition: template
          value_template: "{{ rest_response['status'] < 400  }}"
      then:
        - data:
            prefix: all
          enabled: true
          continue_on_error: true
          response_variable: rest_response
          action: rest_command.emhass_publish_data
      else:
        - metadata: {}
          data:
            level: warning
            message: "{{ rest_response['content'] }}"
            logger: EMHASS.MINUTE
          action: system_log.write
  mode: single
```

```
rest_command:
  emhass_naive_mpc_optim_forecast:
    url: http://localhost:5000/action/naive-mpc-optim
    method: POST
    content_type: "application/json"
    timeout: 30
    payload: >-
      {% set prediction_horizon = states('sensor.emhass_prediction_horizon')|int(0) %}
      {
        "pv_power_forecast": {{
          ([states('sensor.inverter_input_power')|float(0)] +
          (state_attr('sensor.emhass_forecast_data', 'data')|map(attribute='p_pv_forecast')|list)[1:-1]
          )|tojson
        }},
        "load_cost_forecast": {{
          ([states('sensor.epex_spot_data_net_price')|float(0)|round(2)/100] +
          (state_attr('sensor.emhass_forecast_data', 'data')|map(attribute='epexspot_price_eur_per_kwh')|list)[1:-1] 
          )|tojson 
        }},
        "prediction_horizon": {{prediction_horizon}},
        "soc_init": {{states('sensor.batteries_state_of_capacity')|float(0)/100}},
        "soc_final": 1.0,
        "def_total_hours": [0,0],
        "alpha": 1,
        "beta": 0,
        "continual_publish":false
      }
```

### Logs

Accessible under:

* Settings -> Add-ons -> EMHASS -> Log
* Settings -> System -> Logs -> EMHASS

```
2024-09-18 11:29:00,087 - web_server - INFO - Passed runtime parameters: {'pv_power_forecast': [1733.0, 1731, 3689, 5519, 5712, 5341, 4897, 4351, 3747, 3057, 2269, 1477, 762, 349, 275, 185, 86, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 9, 297, 1159, 2020, 2741, 3394, 4036, 4662, 5276, 5742, 5905, 5921, 5676, 5321, 4848, 4327, 3678, 2988, 2209, 1451, 778, 396, 295, 186, 76, 0, 0, 0, 0, 0, 0, 0, 0], 'load_cost_forecast': [0.26539999999999997, 0.26544, 0.20614, 0.20614, 0.19961, 0.19961, 0.1995, 0.1995, 0.20085, 0.20085, 0.24727, 0.24727, 0.30376, 0.30376, 0.33516, 0.33516, 0.35422, 0.35422, 0.32837, 0.32837, 0.31058, 0.31058, 0.30662, 0.30662, 0.2942, 0.2942, 0.30095, 0.30095, 0.29593, 0.29593, 0.29923, 0.29923, 0.29918, 0.29918, 0.2978, 0.2978, 0.30662, 0.30662, 0.32467, 0.32467, 0.3685, 0.3685, 0.35796, 0.35796, 0.32151, 0.32151, 0.29362, 0.29362, 0.26544, 0.26544, 0.20614, 0.20614, 0.19961, 0.19961, 0.1995, 0.1995, 0.20085, 0.20085, 0.24727, 0.24727, 0.30376, 0.30376, 0.33516, 0.33516, 0.35422, 0.35422, 0.32837, 0.32837, 0.31058, 0.31058, 0.30662, 0.30662, 0.2942], 'prediction_horizon': 59, 'soc_init': 0.35, 'soc_final': 1.0, 'def_total_hours': [0, 0], 'alpha': 1, 'beta': 0, 'continual_publish': False}
2024-09-18 11:29:00,087 - web_server - INFO -  >> Setting input data dict
2024-09-18 11:29:00,087 - web_server - INFO - Setting up needed data
2024-09-18 11:29:00,089 - web_server - INFO - Retrieve hass get data method initiated...
2024-09-18 11:29:05,927 - web_server - INFO - Retrieving weather forecast data using method = list
2024-09-18 11:29:05,927 - web_server - INFO - Retrieving data from hass for load forecast using method = mlforecaster
2024-09-18 11:29:05,928 - web_server - INFO - Retrieve hass get data method initiated...
2024-09-18 11:29:17,467 - web_server - INFO -  >> Performing naive MPC optimization...
2024-09-18 11:29:17,467 - web_server - INFO - Performing naive MPC optimization
2024-09-18 11:29:17,471 - web_server - INFO - Perform an iteration of a naive MPC controller
2024-09-18 11:29:17,582 - web_server - INFO - Status: Optimal
2024-09-18 11:29:17,582 - web_server - INFO - Total value of the Cost function = 2.05
2024-09-18 11:29:17,709 - web_server - INFO - Passed runtime parameters: {}
2024-09-18 11:29:17,709 - web_server - INFO -  >> Setting input data dict
2024-09-18 11:29:17,709 - web_server - INFO - Setting up needed data
2024-09-18 11:29:17,710 - web_server - INFO -  >> Publishing data...
2024-09-18 11:29:17,710 - web_server - INFO - Publishing data to HASS instance
2024-09-18 11:29:17,718 - web_server - INFO - Successfully posted to sensor.p_pv_forecast = 1733.0
2024-09-18 11:29:17,724 - web_server - INFO - Successfully posted to sensor.p_load_forecast = 899.31
2024-09-18 11:29:17,728 - web_server - INFO - Successfully posted to sensor.p_pv_curtailment = 0.0
2024-09-18 11:29:17,734 - web_server - INFO - Successfully posted to sensor.p_hybrid_inverter = 899.31
2024-09-18 11:29:17,739 - web_server - INFO - Successfully posted to sensor.p_deferrable0 = 0.0
2024-09-18 11:29:17,744 - web_server - INFO - Successfully posted to sensor.p_batt_forecast = -833.69
2024-09-18 11:29:17,750 - web_server - INFO - Successfully posted to sensor.soc_batt_forecast = 37.5
2024-09-18 11:29:17,755 - web_server - INFO - Successfully posted to sensor.p_grid_forecast = 0.0
2024-09-18 11:29:17,760 - web_server - INFO - Successfully posted to sensor.total_cost_fun_value = 2.05
2024-09-18 11:29:17,764 - web_server - INFO - Successfully posted to sensor.optim_status = Optimal
2024-09-18 11:29:17,768 - web_server - INFO - Successfully posted to sensor.unit_load_cost = 0.2654
2024-09-18 11:29:17,773 - web_server - INFO - Successfully posted to sensor.unit_prod_price = 0.08
```

## Configuration parameters

<img alt="EMHASS" src="https://raw.githubusercontent.com/davidusb-geek/emhass/master/docs/images/emhass_logo.png" align="left" height="50px">

Below are the needed configuration parameters to correctly use the [EMHASS-Add-on](https://github.com/davidusb-geek/emhass-add-on).
<br>This add-on uses the [EMHASS core module](https://github.com/davidusb-geek/emhass).

EMHASS configuration parameters are detailed in the [EMHASS documentation](https://emhass.readthedocs.io/en/latest/index.html).

### Home Assistant (HA) integration

|Parameter|Description|Options|Default|Value|
| ---| --- | ---| --- | --- |
|<sub><sup>hass_url|<sub><sup>URL of your HA instance.||<sub><sup>empty|<sub><sup>empty|
|<sub><sup>long_lived_token|<sub><sup>A Long-Lived Access Token that can be created from the Lovelace profile page.||<sub><sup>empty|<sub><sup>empty|
|<sub><sup>data_path|<sub><sup>Set folder path where EMHASS data will be stored.<br>Selecting /data/ will store data in an enclosed folder, only assessable by the addon itself. Select /share/ to store data in the mounted share folder, accessible outside of the Addon.|<sub><sup>default<br>/data/<br>/share/|<sub><sup>default|<sub><sup>default|
|<sub><sup>logging_level|<sub><sup>Set the logger level.<br>Change to WARNING or ERROR to reduce logging if needed.|<sub><sup>DEBUG<br>INFO<br>WARNING<br>ERROR|<sub><sup>INFO|<sub><sup>INFO|
||
|<sub><sup>optimization_time_step|<sub><sup>The time step (in mins) to resample retrieved data from HA.<br>It should not be defined too low or you will run into memory problems when defining the Linear Programming optimization.||<sub><sup>30|<sub><sup>30|
|<sub><sup>historic_days_to_retrieve<sub><sup>|<sub><sup>We will retrieve data from now and up to 'historic_days_to_retrieve' days.<br>This will be used for the perfect-optim task.||<sub><sup>2|<sub><sup>7|
|<sub><sup>delta_forecast_daily|<sub><sup>Number of days for forecasted data (1 day = 1).||<sub><sup>1|<sub><sup>2|
|<sub><sup>method_ts_round|<sub><sup>Method for timestamp rounding.|<sub><sup>first<br>last<br>nearest|<sub><sup>nearest|<sub><sup>first|
||
|<sub><sup>lp_solver|<sub><sup>Name of the linear programming solver.|<sub><sup>PULP_CBC_CMD<br>GLPK_CMD<br>COIN_CMD|<sub><sup>COIN_CMD|<sub><sup>COIN_CMD|
|<sub><sup>lp_solver_path|<sub><sup>Path to the LP solver.||<sub><sup>/usr/bin/cbc|<sub><sup>/usr/bin/cbc|
|<sub><sup>load_forecast_method|<sub><sup>Load forecast method.<br>Select 'mlforecaster' to use the machine learning forecaster.|<sub><sup>naive<br>csv<br>list<br>mlforecaster|<sub><sup>naive|<sub><sup>mlforecaster|

### Deferrable Load

|Parameter|Description|Options|Default|Value|
| ---| --- | ---| --- | --- |
|<sub><sup>number_of_deferrable_loads|<sub><sup>Number of deferrable loads to consider.||<sub><sup>2|<sub><sup>1|
|<sub><sup>nominal_power_of_deferrable_loads|<sub><sup>Nominal power for each deferrable load (in Watts).<br>Note: Number of items = Number_of_deferrable_loads||<sub><sup>0<br>0|<sub><sup>0<br>0|
|<sub><sup>operating_hours_of_each_deferrable_load|<sub><sup>Total number of hours that each deferrable load should operate.<br>Note: Number of items = Number_of_deferrable_loads||<sub><sup>0<br>0|<sub><sup>0<br>0|
|<sub><sup>start_timesteps_of_each_deferrable_load|<sub><sup>The timestep as from which each deferrable load is allowed to operate. Operation before this timestep is not allowed.<br>If value 0 is given, the deferrable load will be optimized as from the beginning of the complete prediction horizon window.<br>Note: Number of items = Number_of_deferrable_loads||<sub><sup>0<br>0|<sub><sup>0<br>0|
|<sub><sup>end_timesteps_of_each_deferrable_load|<sub><sup>The timestep before which each deferrable load should operate. Operation after this timestep is not allowed.<br>If value 0 is given, the deferrable load optimization window will extend up to the end of the prediction horizon window.<br>Note: Number of items = Number_of_deferrable_loads||<sub><sup>0<br>0|<sub><sup>0<br>0|
|<sub><sup>peak_hours_periods_start_hours|<sub><sup>Start hours of peak hours periods (in 24h HH:MM format).<br>Note: Number of items = Number_of_deferrable_loads||<sub><sup>0<br>0|<sub><sup>"05:54"<br>"17:54"|
|<sub><sup>peak_hours_periods_end_hours|<sub><sup>End hours of peak hours periods (in 24h HH:MM format).<br>Note: Number of items = Number_of_deferrable_loads||<sub><sup>0<br>0|<sub><sup>"09:24"<br>"20:24"|
|<sub><sup>treat_deferrable_load_as_semi_cont|<sub><sup>Define if we should treat each deferrable load as a semi-continuous variable. Semi-continuous variables are variables that can take either their nominal value or zero.<br>Note: Number of items = Number_of_deferrable_loads|<sub><sup>true<br>false|<sub><sup>true<br>true|<sub><sup>true<br>true|
|<sub><sup>set_deferrable_load_single_constant|<sub><sup>Set each deferrable load as a constant fixed value variable with just one startup for each optimization task (ex. each 24h)<br>Note: Number of items = Number_of_deferrable_loads|<sub><sup>true<br>false|<sub><sup>false<br>false|<sub><sup>false<br>false|
|<sub><sup>set_deferrable_startup_penalty|<sub><sup>Add a penalty P (Power) each time the deferrable load turns on.<br>The deferrable load turns on will incur an additional cost of P * list_nominal_power_of_deferrable_loads * cost_of_electricity at that time.<br>Note: Number of items = Number_of_deferrable_loads||<sub><sup>0<br>0|<sub><sup>0<br>0|

### Electricity spot price forecast

|Parameter|Description|Options|Default|Value|Entity|Setting|
| ---| --- | ---| --- | --- | --- | --- |
|<sub><sup>load_cost_forecast_method|<sub><sup>Define the method that will be used for load cost forecast.<br>The options are 'hp_hc_periods' for peak and non-peak hours contracts and 'csv' to load custom cost from CSV file.|<sub><sup>hp_hc_periods<br>csv|<sub><sup>hp_hc_periods|<sub><sup>hp_hc_periods|<sub><sup>sensor.emhass_forecast_data|<sub><sup>attribute='price_eur_per_kwh'|
|<sub><sup>production_price_forecast_method|<sub><sup>Define the method that will be used for PV power production price forecast. This is the price that is payed by the utility for energy injected to the grid.<br>The options are 'constant' for constant fixed value or 'csv' to load custom price forecast from a CSV file.|<sub><sup>constant<br>csv|<sub><sup>constant|<sub><sup>constant|
|<sub><sup>load_peak_hours_cost|<sub><sup>The cost of the electrical energy from the grid during peak hours (in €/kWh).||<sub><sup>0.1907|<sub><sup>0.36|
|<sub><sup>load_offpeak_hours_cost|<sub><sup>The cost of the electrical energy from the grid during non-peak hours (in €/kWh).||<sub><sup>0.1419|<sub><sup>0.28|
|<sub><sup>photovoltaic_production_sell_price|<sub><sup>The paid price for energy injected to the grid from excedent PV production (in €/kWh).||<sub><sup>0.065|<sub><sup>0.08|

### PV power production forecast

Although [Huawei Solar HEMS](https://github.com/heinemannj/huawei_solar_hems) uses the HA [Solcast integration](https://github.com/BJReplay/ha-solcast-solar) for PV power production forecasts, all parameters below must be properly configured because for some modeling task [EMHASS](https://github.com/davidusb-geek/emhass) relies on the [PVLib Python package](https://pvlib-python.readthedocs.io/en/stable/).

[EMHASS PV lib database - dedicated web app](https://emhass-pvlib-database.streamlit.app/) is useful for finding your inverter and solar panel models used by the PVLib module.

More info at:

- [EMHASS PV lib database web app](https://emhass-pvlib-database.streamlit.app/)
- [EMHASS PV lib database](https://github.com/davidusb-geek/emhass-pvlib-database)
- [PVLib Python package](https://pvlib-python.readthedocs.io/en/stable/)
- [Photovoltaic Geographical Information System (PVGIS)](https://re.jrc.ec.europa.eu/pvg_tools/en/tools.html#PVP) by [EU Science Hub](https://joint-research-centre.ec.europa.eu/index_en)<br>See also: [Short introduction about PVGIS](Photovoltaic-Geographical-Information-System-(PVGIS)
- [Solcast Hobby PV Forecast API](https://solcast.com/free-rooftop-solar-forecasting)


**Attention**: The knowledge about below technical parameters is crusial for reliable forcasting whatever tool or service you will use!
<br>


|Parameter|Description|Options|Default|Value|Entity|Setting|
| ---| --- | ---| --- | --- | --- | --- |
|<sub><sup>weather_forecast_method|<sub><sup>Weather forecast method.|<sub><sup>scrapper (ClearOutside)<br>Solcast<br>solar.forecast<br>csv|<sub><sup>scrapper|<sub><sup>scrapper|<sub><sup>sensor.emhass_forecast_data|<sub><sup>attribute='p_pv_forecast'|
|<sub><sup>pv_module_model|<sub><sup>PV module model.<br>Note: This parameter can be a list of strings to enable the simulation of mixed orientation systems, for example one east-facing array (azimuth=90) and one west-facing array (azimuth=270).|||<sub><sup>Trina_Solar_TSM_390DE09_05|
|<sub><sup>pv_inverter_model|<sub><sup>PV inverter model.<br>Note: This parameter can be a list of strings to enable the simulation of mixed orientation systems, for example one east-facing array (azimuth=90) and one west-facing array (azimuth=270).|||<sub><sup>SolaX_Power_Network_Technology__<br>Zhe_jiang__Co___Ltd___A1_Hybrid_7_0_US__240V_|
|<sub><sup>surface_tilt|<sub><sup>Tilt angle of your solar panels.<br>Note: This parameter can be a list of integers to enable the simulation of mixed orientation systems, for example one east-facing array (azimuth=90) and one west-facing array (azimuth=270).|<sub><sup>[0 - 90]|<sub><sup>30|<sub><sup>45|
|<sub><sup>surface_azimuth|<sub><sup>Azimuth of your PV installation.<br>Note: This parameter can be a list of integers to enable the simulation of mixed orientation systems, for example one east-facing array (azimuth=90) and one west-facing array (azimuth=270).|<sub><sup>[0 - 360]|<sub><sup>205|<sub><sup>139|
|<sub><sup>modules_per_string|<sub><sup>Number of modules per string.<br>Note: This parameter can be a list of integers to enable the simulation of mixed orientation systems, for example one east-facing array (azimuth=90) and one west-facing array (azimuth=270).||<sub><sup>16|<sub><sup>10|
|<sub><sup>strings_per_inverter|<sub><sup>Number of used strings per inverter.<br>Note: This parameter can be a list of integers to enable the simulation of mixed orientation systems, for example one east-facing array (azimuth=90) and one west-facing array (azimuth=270).||<sub><sup>1|<sub><sup>2|

### Huawei Smart Energy Controller

|Parameter|Description|Options|Default|Value|Entity|Setting|
| ---| --- | ---| --- | --- | --- | --- |
|<sub><sup>sensor_power_photovoltaics|<sub><sup>Name of the photovoltaic produced power sensor from Home Assistant (in Watts).|||<sub><sup>sensor.inverter_input_power|<sub><sup>sensor.inverter_input_power|
|<sub><sup>sensor_power_load_no_var_loads|<sub><sup>Name of the household power consumption sensor from Home Assistant (in Watts).<br>The deferrable loads that we will want to include in the optimization problem should be substracted from this sensor in HASS.|||<sub><sup>sensor.house_consumption_power|<sub><sup>sensor.house_consumption_power|
|<sub><sup>load_negative|<sub><sup>If the retrived load variable is negative by convention|<sub><sup>true<br>false|<sub><sup>false|<sub><sup>false|<sub><sup>sensor.house_consumption_power|
|<sub><sup>set_zero_min|<sub><sup>To give a special treatment for a minimum value saturation to zero for power consumption data.<br>Values below zero are replaced by nans.|<sub><sup>true<br>false|<sub><sup>true|<sub><sup>true|<sub><sup>sensor.house_consumption_power|
|<sub><sup>maximum_power_from_grid|<sub><sup>The maximum power that can be supplied by the utility grid (consumption in Watts).||<sub><sup>9000|<sub><sup>9000|
|<sub><sup>maximum_power_to_grid|<sub><sup>The maximum power that can be supplied to the utility grid (injection in Watts).||<sub><sup>9000|<sub><sup>6600|<sub><sup>sensor.inverter_power|
|<sub><sup>inverter_is_hybrid|<sub><sup>Set to True to consider that the inverter is hybrid for PV and batteries.<br>A special parameter to consider that the inverter is hybrid for PV and batteries.|<sub><sup>true<br>false|<sub><sup>false|<sub><sup>true|
|<sub><sup>compute_curtailment|<sub><sup>Set to True to compute a PV curtailment variable.<br>A special parameter to define if we will compute a PV curtailment variable.|<sub><sup>true<br>false|<sub><sup>false|<sub><sup>true|

### Huawei Smart String ESS

|Parameter|Description|Options|Default|Value|Entity|Setting|
| ---| --- | ---| --- | --- | --- | --- |
|<sub><sup>set_use_battery|<sub><sup>Battery is present.<br>Set to True if we should consider an energy storage device such as a Li-Ion battery.|<sub><sup>true<br>false|<sub><sup>false|<sub><sup>true|
|<sub><sup>costfun|<sub><sup>Type of cost function (optional).|<sub><sup>profit<br>cost<br>self-consumption|<sub><sup>profit|<sub><sup>self-consumption|<sub><sup>select.batteries_working_mode|<sub><sup>Maximise self consumption|
|<sub><sup>set_total_pv_sell|<sub><sup>Set this parameter to true to consider that all the PV power produced is injected to the grid (No direct self-consumption).<br>The default is false, for a system with direct self-consumption.|<sub><sup>true<br>false|<sub><sup>false|<sub><sup>false|<sub><sup>select.batteries_working_mode|<sub><sup>Maximise self consumption|
|<sub><sup>set_nocharge_from_grid|<sub><sup>Set this to true if you want to forbidden to charge the battery from the grid. The battery will only be charged from excess PV.|<sub><sup>true<br>false|<sub><sup>false|<sub><sup>false|<sub><sup>switch.batteries_charge_from_grid|<sub><sup>on/off<br>by HA automation|
|<sub><sup>set_nodischarge_to_grid|<sub><sup>Set this to true if you want to forbidden to discharge the battery power to the grid.|<sub><sup>true<br>false|<sub><sup>false|<sub><sup>true|<sub><sup>select.batteries_excess_pv_energy_use_in_tou|<sub><sup>Charge|
|<sub><sup>set_battery_dynamic|<sub><sup>Set a power dynamic limiting condition to the battery power.<br>This is an additional constraint on the battery dynamic in power per unit of time.|<sub><sup>true<br>false|<sub><sup>false|<sub><sup>false|
|<sub><sup>battery_dynamic_max|<sub><sup>The maximum positive battery power dynamic.<br>This is the power variation in percentage of battery maximum power.||<sub><sup>0.9|<sub><sup>1|
|<sub><sup>battery_dynamic_min|<sub><sup>The minimum negative battery power dynamic.<br>This is the power variation in percentage of battery maximum power.||<sub><sup>-0.9|<sub><sup>-1|
|<sub><sup>weight_battery_discharge|<sub><sup>An additional weight applied in cost function to battery usage for discharge (currency/kWh).||<sub><sup>0.0|<sub><sup>0.0|
|<sub><sup>weight_battery_charge|<sub><sup>An additional weight applied in cost function to battery usage for charge (currency/kWh).||<sub><sup>0.0|<sub><sup>0.0|
|<sub><sup>battery_discharge_power_max|<sub><sup>Maximum discharge power (in Watts).||<sub><sup>1000|<sub><sup>6600|<sub><sup>sensor.batteries_maximum_discharge_power|
|<sub><sup>battery_charge_power_max|<sub><sup>Maximum charge power (in Watts).||<sub><sup>1000|<sub><sup>7500|<sub><sup>sensor.batteries_maximum_charge_power|
|<sub><sup>battery_discharge_efficiency|<sub><sup>Discharge efficiency.||<sub><sup>0.95|<sub><sup>0.9|**???**|
|<sub><sup>battery_charge_efficiency|<sub><sup>Charge efficiency.||<sub><sup>0.95|<sub><sup>0.9|**???**|
|<sub><sup>battery_nominal_energy_capacity|<sub><sup>Total capacity of the battery stack (in Wh).||<sub><sup>5000|<sub><sup>15000|<sub><sup>sensor.batteries_rated_capacity|
|<sub><sup>battery_minimum_state_of_charge|<sub><sup>Minimum allowable battery state of charge.||<sub><sup>0.3.|<sub><sup>0.05|<sub><sup>number.batteries_end_of_discharge_soc|<sub><sup>5%|
|<sub><sup>battery_maximum_state_of_charge|<sub><sup>Maximum allowable battery state of charge.||<sub><sup>0.9.|<sub><sup>1.0|<sub><sup>number.batteries_end_of_charge_soc|<sub><sup>100%|
|<sub><sup>battery_target_state_of_charge|<sub><sup>Desired battery state of charge at the end of each optimization cycle.||<sub><sup>0.6.|<sub><sup>1.0|<sub><sup>number.batteries_end_of_charge_soc|<sub><sup>100%|

### YAML configuration

```
logging_level: INFO
data_path: default
costfun: self-consumption
sensor_power_photovoltaics: sensor.inverter_input_power
sensor_power_load_no_var_loads: sensor.house_consumption_power
set_total_pv_sell: false
set_nocharge_from_grid: false
set_nodischarge_to_grid: true
maximum_power_from_grid: 9000
maximum_power_to_grid: 6600
number_of_deferrable_loads: 1
list_nominal_power_of_deferrable_loads:
  - nominal_power_of_deferrable_loads: 0
  - nominal_power_of_deferrable_loads: 0
list_operating_hours_of_each_deferrable_load:
  - operating_hours_of_each_deferrable_load: 0
  - operating_hours_of_each_deferrable_load: 0
list_start_timesteps_of_each_deferrable_load:
  - start_timesteps_of_each_deferrable_load: 0
  - start_timesteps_of_each_deferrable_load: 0
list_end_timesteps_of_each_deferrable_load:
  - end_timesteps_of_each_deferrable_load: 0
  - end_timesteps_of_each_deferrable_load: 0
list_peak_hours_periods_start_hours:
  - peak_hours_periods_start_hours: "05:54"
  - peak_hours_periods_start_hours: "17:54"
list_peak_hours_periods_end_hours:
  - peak_hours_periods_end_hours: "09:24"
  - peak_hours_periods_end_hours: "20:24"
list_treat_deferrable_load_as_semi_cont:
  - treat_deferrable_load_as_semi_cont: true
  - treat_deferrable_load_as_semi_cont: true
list_set_deferrable_load_single_constant:
  - set_deferrable_load_single_constant: false
  - set_deferrable_load_single_constant: false
list_set_deferrable_startup_penalty:
  - set_deferrable_startup_penalty: 0
  - set_deferrable_startup_penalty: 0
load_peak_hours_cost: 0.36
load_offpeak_hours_cost: 0.28
photovoltaic_production_sell_price: 0.08
list_pv_module_model:
  - pv_module_model: Trina_Solar_TSM_390DE09_05
list_pv_inverter_model:
  - pv_inverter_model: >-
      SolaX_Power_Network_Technology__Zhe_jiang__Co___Ltd___A1_Hybrid_7_0_US__240V_
list_surface_tilt:
  - surface_tilt: 45
list_surface_azimuth:
  - surface_azimuth: 139
list_modules_per_string:
  - modules_per_string: 10
list_strings_per_inverter:
  - strings_per_inverter: 2
inverter_is_hybrid: true
compute_curtailment: true
set_use_battery: true
battery_nominal_energy_capacity: 15000
hass_url: empty
long_lived_token: empty
optimization_time_step: 30
historic_days_to_retrieve: 7
method_ts_round: first
lp_solver: COIN_CMD
lp_solver_path: /usr/bin/cbc
set_battery_dynamic: false
battery_dynamic_max: 1
battery_dynamic_min: -1
weight_battery_discharge: 0
weight_battery_charge: 0
load_forecast_method: mlforecaster
battery_discharge_power_max: 6600
battery_charge_power_max: 7500
battery_discharge_efficiency: 0.9
battery_charge_efficiency: 0.9
battery_minimum_state_of_charge: 0.05
battery_maximum_state_of_charge: 1
battery_target_state_of_charge: 1
production_price_forecast_method: constant
set_zero_min: true
load_negative: false
load_cost_forecast_method: hp_hc_periods
weather_forecast_method: scrapper
delta_forecast_daily: 2
```