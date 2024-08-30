# Energy Management for Home Assistant (EMHASS)

## Configuration parameters

Below are the needed configuration parameters to correctly use this Add-on.

### Home Assistant (HA) integration

|Parameter|Description|Options|Default|Value|
| ---| --- | ---| --- | --- |
|<sub>hass_url|<sub>URL of your HA instance.||<sub>empty|<sub>empty|
|<sub>long_lived_token|<sub>A Long-Lived Access Token that can be created from the Lovelace profile page.||<sub>empty|<sub>empty|
|<sub>data_path|<sub>Set folder path where EMHASS data will be stored.<br>Selecting /data/ will store data in an enclosed folder, only assessable by the addon itself. Select /share/ to store data in the mounted share folder, accessible outside of the Addon.|<sub>default<br>/data/<br>/share/|<sub>default|<sub>default|
|<sub>logging_level|<sub>Set the logger level.<br>Change to WARNING or ERROR to reduce logging if needed.|<sub>DEBUG<br>INFO<br>WARNING<br>ERROR|<sub>INFO|<sub>INFO|
||
|<sub>optimization_time_step|<sub>The time step (in mins) to resample retrieved data from HA.<br>It should not be defined too low or you will run into memory problems when defining the Linear Programming optimization.||<sub>30|<sub>30|
|<sub>historic_days_to_retrieve<sub>|<sub>We will retrieve data from now and up to 'historic_days_to_retrieve' days.<br>This will be used for the perfect-optim task.||<sub>2|<sub>2|
|<sub>delta_forecast_daily|<sub>Number of days for forecasted data (1 day = 1).||<sub>1|<sub>2|
|<sub>method_ts_round|<sub>Method for timestamp rounding.|<sub>first<br>last<br>nearest|<sub>nearest|<sub>first|
||
|<sub>lp_solver|<sub>Name of the linear programming solver.|<sub>PULP_CBC_CMD<br>GLPK_CMD<br>COIN_CMD|<sub>COIN_CMD|<sub>COIN_CMD|
|<sub>lp_solver_path|<sub>Path to the LP solver.||<sub>/usr/bin/cbc|<sub>/usr/bin/cbc|
|<sub>load_forecast_method|<sub>Load forecast method.<br>Select 'mlforecaster' to use the machine learning forecaster.|<sub>naive<br>csv<br>list<br>mlforecaster|<sub>naive|<sub>mlforecaster|

### Deferrable Load

|Parameter|Description|Options|Default|Value|
| ---| --- | ---| --- | --- |
|<sub>number_of_deferrable_loads|<sub>Number of deferrable loads to consider.||<sub>2|<sub>1|
|<sub>nominal_power_of_deferrable_loads|<sub>Nominal power for each deferrable load (in Watts).<br>Note: Number of items = Number_of_deferrable_loads||<sub>0<br>0|<sub>0<br>0|
|<sub>operating_hours_of_each_deferrable_load|<sub>Total number of hours that each deferrable load should operate.<br>Note: Number of items = Number_of_deferrable_loads||<sub>0<br>0|<sub>0<br>0|
|<sub>start_timesteps_of_each_deferrable_load|<sub>The timestep as from which each deferrable load is allowed to operate. Operation before this timestep is not allowed.<br>If value 0 is given, the deferrable load will be optimized as from the beginning of the complete prediction horizon window.<br>Note: Number of items = Number_of_deferrable_loads||<sub>0<br>0|<sub>0<br>0|
|<sub>end_timesteps_of_each_deferrable_load|<sub>The timestep before which each deferrable load should operate. Operation after this timestep is not allowed.<br>If value 0 is given, the deferrable load optimization window will extend up to the end of the prediction horizon window.<br>Note: Number of items = Number_of_deferrable_loads||<sub>0<br>0|<sub>0<br>0|
|<sub>peak_hours_periods_start_hours|<sub>Start hours of peak hours periods (in 24h HH:MM format).<br>Note: Number of items = Number_of_deferrable_loads||<sub>0<br>0|<sub>"05:54"<br>"17:54"|
|<sub>peak_hours_periods_end_hours|<sub>End hours of peak hours periods (in 24h HH:MM format).<br>Note: Number of items = Number_of_deferrable_loads||<sub>0<br>0|<sub>"09:24"<br>"20:24"|
|<sub>treat_deferrable_load_as_semi_cont|<sub>Define if we should treat each deferrable load as a semi-continuous variable. Semi-continuous variables are variables that can take either their nominal value or zero.<br>Note: Number of items = Number_of_deferrable_loads|<sub>true<br>false|<sub>true<br>true|<sub>true<br>true|
|<sub>set_deferrable_load_single_constant|<sub>Set each deferrable load as a constant fixed value variable with just one startup for each optimization task (ex. each 24h)<br>Note: Number of items = Number_of_deferrable_loads|<sub>true<br>false|<sub>false<br>false|<sub>false<br>false|
|<sub>set_deferrable_startup_penalty|<sub>Add a penalty P (Power) each time the deferrable load turns on.<br>The deferrable load turns on will incur an additional cost of P * list_nominal_power_of_deferrable_loads * cost_of_electricity at that time.<br>Note: Number of items = Number_of_deferrable_loads||<sub>0<br>0|<sub>0<br>0|

### Electricity spot price forecast

|Parameter|Description|Options|Default|Value|Entity|Setting|
| ---| --- | ---| --- | --- | --- | --- |
|<sub>load_cost_forecast_method|<sub>Define the method that will be used for load cost forecast.<br>The options are 'hp_hc_periods' for peak and non-peak hours contracts and 'csv' to load custom cost from CSV file.|<sub>hp_hc_periods<br>csv|<sub>hp_hc_periods|<sub>hp_hc_periods|
|<sub>production_price_forecast_method|<sub>Define the method that will be used for PV power production price forecast. This is the price that is payed by the utility for energy injected to the grid.<br>The options are 'constant' for constant fixed value or 'csv' to load custom price forecast from a CSV file.|<sub>constant<br>csv|<sub>constant|<sub>constant|
|<sub>load_peak_hours_cost|<sub>The cost of the electrical energy from the grid during peak hours (in €/kWh).||<sub>0.1907|<sub>0.36|
|<sub>load_offpeak_hours_cost|<sub>The cost of the electrical energy from the grid during non-peak hours (in €/kWh).||<sub>0.1419|<sub>0.28|
|<sub>photovoltaic_production_sell_price|<sub>The paid price for energy injected to the grid from excedent PV production (in €/kWh).||<sub>0.065|<sub>0.08|

### PV power production forecast

|Parameter|Description|Options|Default|Value|Entity|Setting|
| ---| --- | ---| --- | --- | --- | --- |
|<sub>weather_forecast_method|<sub>Weather forecast method.|<sub>scrapper (ClearOutside)<br>Solcast<br>solar.forecast<br>csv|<sub>scrapper|<sub>scrapper|XXXXX|XXXXX|
|<sub>pv_module_model|<sub>PV module model.<br>Note: This parameter can be a list of strings to enable the simulation of mixed orientation systems, for example one east-facing array (azimuth=90) and one west-facing array (azimuth=270).|||<sub><sup>Trina_Solar_TSM_390DE09_05|
|<sub>pv_inverter_model|<sub>PV inverter model.<br>Note: This parameter can be a list of strings to enable the simulation of mixed orientation systems, for example one east-facing array (azimuth=90) and one west-facing array (azimuth=270).|||<sub><sup>SolaX_Power_Network_Technology__<br>Zhe_jiang__Co___Ltd___A1_Hybrid_7_0_US__240V_|
|<sub>surface_tilt|<sub>Tilt angle of your solar panels.<br>Note: This parameter can be a list of integers to enable the simulation of mixed orientation systems, for example one east-facing array (azimuth=90) and one west-facing array (azimuth=270).|<sub>[0 - 90]|<sub>30|<sub>45|
|<sub>surface_azimuth|<sub>Azimuth of your PV installation.<br>Note: This parameter can be a list of integers to enable the simulation of mixed orientation systems, for example one east-facing array (azimuth=90) and one west-facing array (azimuth=270).|<sub>[0 - 360]|<sub>205|<sub>139|
|<sub>modules_per_string|<sub>Number of modules per string.<br>Note: This parameter can be a list of integers to enable the simulation of mixed orientation systems, for example one east-facing array (azimuth=90) and one west-facing array (azimuth=270).||<sub>16|<sub>10|
|<sub>strings_per_inverter|<sub>Number of used strings per inverter.<br>Note: This parameter can be a list of integers to enable the simulation of mixed orientation systems, for example one east-facing array (azimuth=90) and one west-facing array (azimuth=270).||<sub>1|<sub>2|

### Huawei Smart Energy Controller

|Parameter|Description|Options|Default|Value|Entity|Setting|
| ---| --- | ---| --- | --- | --- | --- |
|<sub>sensor_power_photovoltaics|<sub>Name of the photovoltaic produced power sensor from Home Assistant (in Watts).|||<sub>sensor.inverter_input_power|<sub>sensor.inverter_input_power|
|<sub>sensor_power_load_no_var_loads|<sub>Name of the household power consumption sensor from Home Assistant (in Watts).<br>The deferrable loads that we will want to include in the optimization problem should be substracted from this sensor in HASS.|||<sub>sensor.house_consumption_power|<sub>sensor.house_consumption_power|
|<sub>load_negative|<sub>If the retrived load variable is negative by convention|<sub>true<br>false|<sub>false|<sub>false|<sub>sensor.house_consumption_power|
|<sub>set_zero_min|<sub>To give a special treatment for a minimum value saturation to zero for power consumption data.<br>Values below zero are replaced by nans.|<sub>true<br>false|<sub>true|<sub>true|<sub>sensor.house_consumption_power|
|<sub>maximum_power_from_grid|<sub>The maximum power that can be supplied by the utility grid (consumption in Watts).||<sub>9000|<sub>9000|**???**|
|<sub>maximum_power_to_grid|<sub>The maximum power that can be supplied to the utility grid (injection in Watts).||<sub>9000|<sub>6600|<sub>sensor.inverter_power|
|<sub>inverter_is_hybrid|<sub>Set to True to consider that the inverter is hybrid for PV and batteries.<br>A special parameter to consider that the inverter is hybrid for PV and batteries.|<sub>true<br>false|<sub>false|<sub>true|
|<sub>compute_curtailment|<sub>Set to True to compute a PV curtailment variable.<br>A special parameter to define if we will compute a PV curtailment variable.|<sub>true<br>false|<sub>false|<sub>true|

### Huawei Smart String ESS

|Parameter|Description|Options|Default|Value|Entity|Setting|
| ---| --- | ---| --- | --- | --- | --- |
|<sub>costfun|<sub>Type of cost function (optional).|<sub>profit<br>cost<br>self-consumption|<sub>profit|<sub>self-consumption|<sub>select.batteries_working_mode|<sub>Maximise self consumption|
|<sub>set_total_pv_sell|<sub>Set this parameter to true to consider that all the PV power produced is injected to the grid (No direct self-consumption).<br>The default is false, for a system with direct self-consumption.|<sub>true<br>false|<sub>false|<sub>false|<sub>select.batteries_working_mode|<sub>Maximise self consumption|
|<sub>set_nocharge_from_grid|<sub>Set this to true if you want to forbidden to charge the battery from the grid. The battery will only be charged from excess PV.|<sub>true<br>false|<sub>false|<sub>false|<sub>switch.batteries_charge_from_grid|<sub>on/off<br>by HA automation|
|<sub>set_nodischarge_to_grid|<sub>Set this to true if you want to forbidden to discharge the battery power to the grid.|<sub>true<br>false|<sub>false|<sub>true|<sub>select.batteries_excess_pv_energy_use_in_tou|<sub>Charge|
|<sub>set_use_battery|<sub>Set to True if we should consider an energy storage device such as a Li-Ion battery. Defaults to False.|
|<sub>set_battery_dynamic|<sub>Set a power dynamic limiting condition to the battery power. This is an additional constraint on the battery dynamic in power per unit of time.|
|<sub>battery_dynamic_max|<sub>The maximum positive battery power dynamic. This is the power variation in percentage of battery maximum power.|
|<sub>battery_dynamic_min|<sub>The minimum negative battery power dynamic. This is the power variation in percentage of battery maximum power.|
|<sub>weight_battery_discharge|<sub>An additional weight applied in cost function to battery usage for discharge.|
|<sub>weight_battery_charge|<sub>An additional weight applied in cost function to battery usage for charge.|
|<sub>battery_discharge_power_max|<sub>The maximum discharge power in Watts. Defaults to 1000.|
|<sub>battery_charge_power_max|<sub>The maximum charge power in Watts. Defaults to 1000.|
|<sub>battery_discharge_efficiency|<sub>The discharge efficiency. Defaults to 0.95.|
|<sub>battery_charge_efficiency|<sub>The charge efficiency. Defaults to 0.95.|
|<sub>battery_nominal_energy_capacity|<sub>The total capacity of the battery stack in Wh. Defaults to 5000.|
|<sub>battery_minimum_state_of_charge|<sub>The minimun allowable battery state of charge. Defaults to 0.3.|
|<sub>battery_maximum_state_of_charge|<sub>The maximum allowable battery state of charge. Defaults to 0.9.|
|<sub>battery_target_state_of_charge|<sub>The desired battery state of charge at the end of each optimization cycle. Defaults to 0.6.|











