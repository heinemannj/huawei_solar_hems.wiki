# Energy Management for Home Assistant (EMHASS)

## Configuration parameters for Huawei Smart Energy Controller and Smart String ESS

These are the configuration parameters needed to correctly use this Add-on:

|Parameter|Description|Options|Default|Value|Entity|Setting|
| ---| --- | ---| --- | --- | --- | --- |
|hass_url|URL of your Home Assistant instance.||empty|empty|
|long_lived_token|A Long-Lived Access Token that can be created from the Lovelace profile page.||empty|empty|
|costfun|Define the type of cost function (optional).|profit<br>cost<br>self-consumption|profit|self-consumption|select.batteries_working_mode|Maximise self consumption|
|optimization_time_step|The time step to resample retrieved data from hass. This parameter is given in minutes. It should not be defined too low or you will run into memory problems when defining the Linear Programming optimization. Defaults to 30.|
|historic_days_to_retrieve|We will retrieve data from now and up to historic_days_to_retrieve days. Defaults to 2. This will be used for the perfect-optim task.|
|method_ts_round|Set the method for timestamp rounding, options are: first, last and nearest.|
|set_total_pv_sell|Set this parameter to true to consider that all the PV power produced is injected to the grid. No direct self-consumption. The default is false, for as system with direct self-consumption.|
|lp_solver|Set the name of the linear programming solver that will be used. Defaults to 'COIN_CMD'. The options are 'PULP_CBC_CMD', 'GLPK_CMD' and 'COIN_CMD'.|
|lp_solver_path|Set the path to the LP solver. Defaults to '/usr/bin/cbc'.|
|set_nocharge_from_grid|Set this to true if you want to forbidden to charge the battery from the grid. The battery will only be charged from excess PV.
|set_nodischarge_to_grid|Set this to true if you want to forbidden to discharge the battery power to the grid.|
|set_battery_dynamic|Set a power dynamic limiting condition to the battery power. This is an additional constraint on the battery dynamic in power per unit of time.|
|battery_dynamic_max|The maximum positive battery power dynamic. This is the power variation in percentage of battery maximum power.|
|battery_dynamic_min|The minimum negative battery power dynamic. This is the power variation in percentage of battery maximum power.|
|weight_battery_discharge|An additional weight applied in cost function to battery usage for discharge.|
|weight_battery_charge|An additional weight applied in cost function to battery usage for charge.|
|load_forecast_method|The load forecast method. This defaults to 'naive'. The available options are 'csv', 'list' or 'mlforecaster' to use the machine learning forecaster.|
|sensor_power_photovoltaics|This is the name of the photovoltaic produced power sensor in Watts from Home Assistant. For example: 'sensor.power_photovoltaics'.|
|sensor_power_load_no_var_loads|The name of the household power consumption sensor in Watts from Home Assistant. The deferrable loads that we will want to include in the optimization problem should be substracted from this sensor in HASS. For example: 'sensor.power_load_no_var_loads'|
|number_of_deferrable_loads|Define the number of deferrable loads to consider. Defaults to 2.|
|nominal_power_of_deferrable_loads|The nominal power for each deferrable load in Watts. This is a list of comma separated values with a number of elements consistent with the number of deferrable loads defined before. For example: 3000, 750|
|operating_hours_of_each_deferrable_load|The total number of hours that each deferrable load should operate. A list of comma separated values. For example: 5, 8|
|peak_hours_periods_start_hours|This is a list of start hours of peak hours periods. A list of hours in 24h HH:MM format.|
|peak_hours_periods_end_hours|This is a list of end hours of peak hours periods. A list of hours in 24h HH:MM format.|
|treat_deferrable_load_as_semi_cont|Define if we should treat each deferrable load as a semi-continuous variable. Semi-continuous variables are variables that can take either their nominal value or zero.|
|load_peak_hours_cost|The cost of the electrical energy from the grid during peak hours in €/kWh. Defaults to 0.1907.|
|load_offpeak_hours_cost|The cost of the electrical energy from the grid during non-peak hours in €/kWh. Defaults to 0.1419.|
|photovoltaic_production_sell_price|The paid price for energy injected to the grid from excedent PV production in €/kWh. Defaults to 0.065.|
|maximum_power_from_grid|The maximum power that can be supplied by the utility grid in Watts (consumption). Defaults to 9000.|
|maximum_power_to_grid|The maximum power that can be supplied to the utility grid in Watts (injection). Defaults to 9000.|
|pv_module_model|The PV module model. For example: 'CSUN_Eurasia_Energy_Systems_Industry_and_Trade_CSUN295_60M'. This parameter can be a list of strings to enable the simulation of mixed orientation systems, for example one east-facing array (azimuth=90) and one west-facing array (azimuth=270). When finding the correct model for your installation remember to replace all the special characters in the model name by '_'.|
|pv_inverter_model|The PV inverter model. For example: 'Fronius_International_GmbH__Fronius_Primo_5_0_1_208_240__240V_'. This parameter can be a list of strings to enable the simulation of mixed orientation systems, for example one east-facing array (azimuth=90) and one west-facing array (azimuth=270). When finding the correct model for your installation remember to replace all the special characters in the model name by '_'.|
|surface_tilt|The tilt angle of your solar panels. This is a value between 0 and 90. Defaults to 30. This parameter can be a list of integers to enable the simulation of mixed orientation systems, for example one east-facing array (azimuth=90) and one west-facing array (azimuth=270).|
|surface_azimuth|The azimuth of your PV installation. This is a value between 0 and 360. Defaults to 205. This parameter can be a list of integers to enable the simulation of mixed orientation systems, for example one east-facing array (azimuth=90) and one west-facing array (azimuth=270).|
|modules_per_string|The number of modules per string. Defaults to 16. This parameter can be a list of integers to enable the simulation of mixed orientation systems, for example one east-facing array (azimuth=90) and one west-facing array (azimuth=270).|
|strings_per_inverter|The number of used strings per inverter. Defaults to 1. This parameter can be a list of integers to enable the simulation of mixed orientation systems, for example one east-facing array (azimuth=90) and one west-facing array (azimuth=270).|
|inverter_is_hybrid|Set to True to consider that the installation inverter is hybrid for PV and batteries. (Default False).|
|compute_curtailment|Set to True to compute a PV curtailment variable. (Default False).|
|set_use_battery|Set to True if we should consider an energy storage device such as a Li-Ion battery. Defaults to False.|
|battery_discharge_power_max|The maximum discharge power in Watts. Defaults to 1000.|
|battery_charge_power_max|The maximum charge power in Watts. Defaults to 1000.|
|battery_discharge_efficiency|The discharge efficiency. Defaults to 0.95.|
|battery_charge_efficiency|The charge efficiency. Defaults to 0.95.|
|battery_nominal_energy_capacity|The total capacity of the battery stack in Wh. Defaults to 5000.|
|battery_minimum_state_of_charge|The minimun allowable battery state of charge. Defaults to 0.3.|
|battery_maximum_state_of_charge|The maximum allowable battery state of charge. Defaults to 0.9.|
|battery_target_state_of_charge|The desired battery state of charge at the end of each optimization cycle. Defaults to 0.6.|














