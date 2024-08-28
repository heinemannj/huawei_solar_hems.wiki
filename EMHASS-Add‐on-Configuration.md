# Energy Management for Home Assistant (EMHASS)

## Configuration parameters

Below are the needed configuration parameters to correctly use this Add-on.

### Home Assistant (HA) integration

|Parameter|Description|Options|Default|Value|
| ---| --- | ---| --- | --- |
|<sub>hass_url|<sub>URL of your HA instance.||<sub>empty|<sub>empty|
|<sub>long_lived_token|<sub>A Long-Lived Access Token that can be created from the Lovelace profile page.||<sub>empty|<sub>empty|
||
|<sub>optimization_time_step|<sub>The time step (in mins) to resample retrieved data from HA.<br>It should not be defined too low or you will run into memory problems when defining the Linear Programming optimization.||<sub>30|<sub>30|
|<sub>historic_days_to_retrieve<sub>|<sub>We will retrieve data from now and up to 'historic_days_to_retrieve' days.<br>This will be used for the perfect-optim task.||<sub>2|<sub>2|
|<sub>delta_forecast_daily|<sub>Number of days for forecasted data (1 day = 1).||<sub>1|<sub>2|
|<sub>method_ts_round|<sub>Method for timestamp rounding.|<sub>first<br>last<br>nearest|<sub>nearest|<sub>first|
||
|<sub>lp_solver|<sub>Name of the linear programming solver.|<sub>PULP_CBC_CMD<br>GLPK_CMD<br>COIN_CMD|<sub>COIN_CMD|<sub>COIN_CMD|
|<sub>lp_solver_path|<sub>Path to the LP solver.||<sub>/usr/bin/cbc|<sub>/usr/bin/cbc|
|<sub>load_forecast_method|<sub>Load forecast method.<br>Select 'mlforecaster' to use the machine learning forecaster.|<sub>naive<br>csv<br>list<br>mlforecaster|<sub>naive|<sub>mlforecaster|

### SolCast PV power production forecast

|Parameter|Description|Options|Default|Value|Entity|Setting|
| ---| --- | ---| --- | --- | --- | --- |
|<sub>weather_forecast_method|<sub>Weather forecast method.|<sub>scrapper (ClearOutside)<br>Solcast<br>solar.forecast<br>csv|<sub>scrapper|<sub>scrapper|XXXXX|XXXXX|

### Huawei Smart Energy Controller and Smart String ESS

|Parameter|Description|Options|Default|Value|Entity|Setting|
| ---| --- | ---| --- | --- | --- | --- |
|<sub>costfun|<sub>Type of cost function (optional).|<sub>profit<br>cost<br>self-consumption|<sub>profit|<sub>self-consumption|<sub>select.batteries_working_mode|<sub>Maximise self consumption|
|<sub>sensor_power_photovoltaics|<sub>Name of the photovoltaic produced power sensor (in Watts) from Home Assistant.|||<sub>sensor.inverter_input_power|<sub>sensor.inverter_input_power|
|<sub>sensor_power_load_no_var_loads|<sub>Name of the household power consumption sensor (in Watts) from Home Assistant.<br>The deferrable loads that we will want to include in the optimization problem should be substracted from this sensor in HASS.|||<sub>sensor.house_consumption_power|<sub>sensor.house_consumption_power|
|<sub>load_negative|<sub>If the retrived load variable is negative by convention|<sub>true<br>false|<sub>false|<sub>false|<sub>sensor.house_consumption_power|
|<sub>set_zero_min|<sub>To give a special treatment for a minimum value saturation to zero for power consumption data.<br>Values below zero are replaced by nans.|<sub>true<br>false|<sub>true|<sub>true|<sub>sensor.house_consumption_power|
|<sub>set_total_pv_sell|<sub>Set this parameter to true to consider that all the PV power produced is injected to the grid (No direct self-consumption).<br>The default is false, for a system with direct self-consumption.|<sub>true<br>false|<sub>false|<sub>false|<sub>select.batteries_working_mode|<sub>Maximise self consumption|
|<sub>set_nocharge_from_grid|<sub>Set this to true if you want to forbidden to charge the battery from the grid. The battery will only be charged from excess PV.|<sub>true<br>false|<sub>false|<sub>false|<sub>switch.batteries_charge_from_grid|<sub>on/off<br>by HA automation|
|<sub>set_nodischarge_to_grid|<sub>Set this to true if you want to forbidden to discharge the battery power to the grid.|<sub>true<br>false|<sub>false|<sub>true|<sub>select.batteries_excess_pv_energy_use_in_tou|<sub>Charge|
|<sub>set_battery_dynamic|<sub>Set a power dynamic limiting condition to the battery power. This is an additional constraint on the battery dynamic in power per unit of time.|
|<sub>battery_dynamic_max|<sub>The maximum positive battery power dynamic. This is the power variation in percentage of battery maximum power.|
|<sub>battery_dynamic_min|<sub>The minimum negative battery power dynamic. This is the power variation in percentage of battery maximum power.|
|<sub>weight_battery_discharge|<sub>An additional weight applied in cost function to battery usage for discharge.|
|<sub>weight_battery_charge|<sub>An additional weight applied in cost function to battery usage for charge.|
|<sub>number_of_deferrable_loads|<sub>Define the number of deferrable loads to consider. Defaults to 2.|
|<sub>nominal_power_of_deferrable_loads|<sub>The nominal power for each deferrable load in Watts. This is a list of comma separated values with a number of elements consistent with the number of deferrable loads defined before. For example: 3000, 750|
|<sub>operating_hours_of_each_deferrable_load|<sub>The total number of hours that each deferrable load should operate. A list of comma separated values. For example: 5, 8|
|<sub>peak_hours_periods_start_hours|<sub>This is a list of start hours of peak hours periods. A list of hours in 24h HH:MM format.|
|<sub>peak_hours_periods_end_hours|<sub>This is a list of end hours of peak hours periods. A list of hours in 24h HH:MM format.|
|<sub>treat_deferrable_load_as_semi_cont|<sub>Define if we should treat each deferrable load as a semi-continuous variable. Semi-continuous variables are variables that can take either their nominal value or zero.|
|<sub>load_peak_hours_cost|<sub>The cost of the electrical energy from the grid during peak hours in €/kWh. Defaults to 0.1907.|
|<sub>load_offpeak_hours_cost|<sub>The cost of the electrical energy from the grid during non-peak hours in €/kWh. Defaults to 0.1419.|
|<sub>photovoltaic_production_sell_price|<sub>The paid price for energy injected to the grid from excedent PV production in €/kWh. Defaults to 0.065.|
|<sub>maximum_power_from_grid|<sub>The maximum power that can be supplied by the utility grid in Watts (consumption). Defaults to 9000.|
|<sub>maximum_power_to_grid|<sub>The maximum power that can be supplied to the utility grid in Watts (injection). Defaults to 9000.|
|<sub>pv_module_model|<sub>The PV module model. For example: 'CSUN_Eurasia_Energy_Systems_Industry_and_Trade_CSUN295_60M'. This parameter can be a list of strings to enable the simulation of mixed orientation systems, for example one east-facing array (azimuth=90) and one west-facing array (azimuth=270). When finding the correct model for your installation remember to replace all the special characters in the model name by '_'.|
|<sub>pv_inverter_model|<sub>The PV inverter model. For example: 'Fronius_International_GmbH__Fronius_Primo_5_0_1_208_240__240V_'. This parameter can be a list of strings to enable the simulation of mixed orientation systems, for example one east-facing array (azimuth=90) and one west-facing array (azimuth=270). When finding the correct model for your installation remember to replace all the special characters in the model name by '_'.|
|<sub>surface_tilt|<sub>The tilt angle of your solar panels. This is a value between 0 and 90. Defaults to 30. This parameter can be a list of integers to enable the simulation of mixed orientation systems, for example one east-facing array (azimuth=90) and one west-facing array (azimuth=270).|
|<sub>surface_azimuth|<sub>The azimuth of your PV installation. This is a value between 0 and 360. Defaults to 205. This parameter can be a list of integers to enable the simulation of mixed orientation systems, for example one east-facing array (azimuth=90) and one west-facing array (azimuth=270).|
|<sub>modules_per_string|<sub>The number of modules per string. Defaults to 16. This parameter can be a list of integers to enable the simulation of mixed orientation systems, for example one east-facing array (azimuth=90) and one west-facing array (azimuth=270).|
|<sub>strings_per_inverter|<sub>The number of used strings per inverter. Defaults to 1. This parameter can be a list of integers to enable the simulation of mixed orientation systems, for example one east-facing array (azimuth=90) and one west-facing array (azimuth=270).|
|<sub>inverter_is_hybrid|<sub>Set to True to consider that the installation inverter is hybrid for PV and batteries. (Default False).|
|<sub>compute_curtailment|<sub>Set to True to compute a PV curtailment variable. (Default False).|
|<sub>set_use_battery|<sub>Set to True if we should consider an energy storage device such as a Li-Ion battery. Defaults to False.|
|<sub>battery_discharge_power_max|<sub>The maximum discharge power in Watts. Defaults to 1000.|
|<sub>battery_charge_power_max|<sub>The maximum charge power in Watts. Defaults to 1000.|
|<sub>battery_discharge_efficiency|<sub>The discharge efficiency. Defaults to 0.95.|
|<sub>battery_charge_efficiency|<sub>The charge efficiency. Defaults to 0.95.|
|<sub>battery_nominal_energy_capacity|<sub>The total capacity of the battery stack in Wh. Defaults to 5000.|
|<sub>battery_minimum_state_of_charge|<sub>The minimun allowable battery state of charge. Defaults to 0.3.|
|<sub>battery_maximum_state_of_charge|<sub>The maximum allowable battery state of charge. Defaults to 0.9.|
|<sub>battery_target_state_of_charge|<sub>The desired battery state of charge at the end of each optimization cycle. Defaults to 0.6.|














