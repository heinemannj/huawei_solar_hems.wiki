# Overview

![image](https://github.com/wlcrs/huawei_solar/assets/3251642/227ac480-57c8-4ce5-8438-0b672f43bffa)

# Flows, Definitions and Calculations

The diagram and the table below shows the definitions and calculations used for the power- and energy flows between the Solar PV, House, Batteries, and Grid. These definitions are used in the naming convention of the custom template sensors included in the "Huawei Solar HEMS packages".

| Dashboard: Level 6|
| -----------------------------------------------------------------------------------------------|
| ![Dashboard-6](https://github.com/heinemannj/huawei_solar_ems/blob/main/assets/dashboard-6.png)|

## PV system

### Power flows

|<sub>Reg|<sub>Entity|<sub>Unit|<sub>Calculation|<sub>Type|<sub>Integration|
| ---:| --- | ---:| --- | --- | --- |
|<sub>**32016**|<sub>Inverter_PV_1_Voltage</sub><br><sup>**pv_1_voltage**|<sub>V||<sub>sensor|<sub>Huawei Solar|
|<sub>**32017**|<sub>Inverter_PV_1_Current</sub><br><sup>**pv_1_current**|<sub>A||<sub>sensor|<sub>Huawei Solar|
||<sub>Inverter_PV_1_Power</sub><br><sup>**pv_1_power**|<sub>W|<sub>= pv_1_voltage * pv_1_current<br>= **[32016] * [32017]**|<sub>sensor|<sub>Template|
|<sub>**32018**|<sub>Inverter_PV_2_Voltage</sub><br><sup>**pv_2_voltage**|<sub>V||<sub>sensor|<sub>Huawei Solar|
|<sub>**32019**|<sub>Inverter_PV_2_Current</sub><br><sup>**pv_2_current**|<sub>A||<sub>sensor|<sub>Huawei Solar|
||<sub>Inverter_PV_2_Power</sub><br><sup>**pv_2_power**|<sub>W|<sub>= pv_2_voltage * pv_2_current<br>= **[32018] * [32019]**|<sub>sensor|<sub>Template|
||<sub>Inverter_PV_Power</sub><br><sup>**pv_power**|<sub>W|<sub>= pv_1_power + pv_2_power<br>= **[32016] * [32017]** + **[32018] * [32019]**|<sub>sensor|<sub>Template|
|<sub>**32064**|<sub>Inverter_Input_Power</sub><br><sup>**inv_in_power**|<sub>W||<sub>sensor|<sub>Huawei Solar|
||<sub>~Inverter_Input_Power_Corrected~</sub><br><sup>inv_in_power_corrected|<sub>W|~<sub>= [32064]*n~|<sub>sensor|<sub>Template|
|<sub>**32080**|<sub>Inverter_Active_Power</sub><br><sup>**inv_active_power**|<sub>W|<sub>In(-), Out(+)|<sub>sensor|<sub>Huawei Solar|
|<sub>37765|<sub>~Batteries_Charge_Discharge_Power~|<sub>W|<sub>= bat_active_power<br>= inv_in_power - inv_active_power<br>In(+), Out(-)|<sub>sensor|<sub>Huawei Solar|
||<sub>Batteries_Active_Power</sub><br><sup>**bat_active_power**|<sub>W|<sub>= inv_in_power - inv_active_power<br>**= [32064] - [32080]**<br>In(+), Out(-)|<sub>sensor|<sub>Template|
||<sub>Batteries_Charge_Power</sub><br><sup>**bat_in_power**</sup>|<sub>W|<sub>= max(0, **bat_active_power**)<br>= max(0, **[32064] - [32080]**)|<sub>sensor|<sub>Template|
||<sub>Batteries_Charge_Power_Mean_30min</sub><br><sup>**bat_in_power_mean_30min**|<sub>W|<sub>= statistics(bat_in_power, mean, 0.5h)<br>= statistics(max(0, **[32064] - [32080]**, mean, 0.5h)|<sub>sensor|<sub>Statistics|
||<sub>Batteries_Charge_from_Grid_Power</sub><br><sup>**inv_in_grid_power**|<sub>W|<sub>= -min(0, inv_active_power)<br>= -min(0, **[32080]**)|<sub>sensor|<sub>Template|
||<sub>Batteries_Discharge_Power</sub><br><sup>**bat_out_power**</sup>|<sub>W|<sub>= -min(0, bat_active_power**)<br>= -min(0, **[32064] - [32080]**)|<sub>sensor|<sub>Template|
||<sub>Batteries_Discharge_Power_Mean_24h</sub><br><sup>**bat_out_power_mean_24h**|<sub>W|<sub>= statistics(bat_out_power, mean, 24h)<br>= statistics(-min(0, **[32064] - [32080]**), mean, 24h)|<sub>sensor|<sub>Statistics|
|<sub>**37113**|<sub>Power_Meter_Active_Power</sub><br><sup>**grid_active_power**|<sub>W|<sub>In(-), Out(+)|<sub>sensor|<sub>Huawei Solar|
||<sub>Grid_Import_Power</sub><br><sup>grid_in_power</sup>|<sub>W|<sub>= -min(0, **grid_active_power**)<br>= -min(0, **[37113]**)|<sub>sensor|<sub>Template|
||<sub>Grid_Export_Power</sub><br><sup>grid_out_power</sup>|<sub>W|<sub>= max(0, **grid_active_power**)<br>= max(0, **[37113]**)|<sub>sensor|<sub>Template|
||<sub>House_Consumption_Power</sub><br><sup>**house_power**|<sub>W|<sub>= inv_in_power - bat_active_power - grid_active_power<br>= inv_in_power - (inv_in_power - inv_active_power) - grid_active_power<br>= inv_active_power - grid_active_power<br>= **[32080] - [37113]**|<sub>sensor|<sub>Template|

### Energy flows

|<sub>Reg|<sub>Entity|<sub>Unit|<sub>Calculation|<sub>Type|<sub>Integration|
| ---:| --- | ---:| --- | --- | --- |
|<sub>**32108**|<sub>Inverter_Total_DC_Input_Energy</sub><br><sup>**pv_yield_total**|<sub>kWh|<sub>= pv_yield_strings|<sub>sensor|<sub>Huawei Solar|
||<sub>PV_Yield_Quarter_Hourly<br>PV_Yield_Hourly<br>PV_Yield_Daily</sub><br><sup>**pv_yield**|<sub>kWh|<sub>= UM(pv_yield_total)<br>= UM(**[32108]**)|<sub>sensor|<sub>Utility Meter|
||<sub>**PV_Yield_Strings**|<sub>kWh|<sub>= integration(pv_power, left)<br>= integration(**[32016] * [32017] + [32018] * [32019]**, left)|<sub>sensor|<sub>Integral|
||<sub>PV_Yield_Strings_Quarter_Hourly<br>PV_Yield_Strings_Hourly<br>PV_Yield_Strings_Daily|<sub>kWh|<sub>= UM(**pv_yield_strings**)|<sub>sensor|<sub>Utility Meter|
||<sub>**Solar_Yield**|<sub>kWh|<sub>= integration(inv_in_power, left)<br>= integration(**[32064]**, left)|<sub>sensor|<sub>Integral|
||<sub>Solar_Yield_Quarter_Hourly<br>Solar_Yield_Hourly<br>Solar_Yield_Daily</sub><br><sup>**inv_in_solar**|<sub>kWh|<sub>= UM(**[solar_yield]**)|<sub>sensor|<sub>Utility Meter|
||<sub>~inverter_total_solar_yield~</sub><br><sup>~FusionSolar_Yield_Total~<sup>|<sub>kWh|<sub>= max(0, (inv_out_total - bat_out_total + bat_in_total))<br>= max(0, ([32106] - [37068] + [37066]))|<sub>sensor|<sub>Template|
||<sub>~inverter_daily_solar_yield~</sub><br><sup>~FusionSolar_Yield~<sup>|<sub>kWh|<sub>= max(0, (inv_out - bat_out + bat_in))<br>= max(0, ([32114] - [37017] + [37015]))|<sub>sensor|<sub>Template|
|<sub>**32106**|<sub>Inverter_Total_Yield</sub><br><sup>**inv_out_total**|<sub>kWh||<sub>sensor|<sub>Huawei Solar|
||<sub>Inverter_Yield_Quarter_Hourly<br>Inverter_Yield_Hourly<br>Inverter_Yield_Weekly</sub><br><sup>inv_out_weekly</sup><sub><br>Inverter_Yield_Monthly</sub><br><sup>inv_out_monthly</sup><sub><br>Inverter_Yield_Yearly</sub><br><sup>inv_out_yearly|<sub>kWh|<sub>= UM(**inv_out_total**)<br>= UM(**[32106]**)|<sub>sensor|<sub>Utility Meter|
|<sub>**32114**|<sub>Inverter_Daily_Yield</sub><br><sup>**inv_out**|<sub>kWh||<sub>sensor|<sub>Huawei Solar|
|<sub>**37119**|<sub>Power_Meter_Exported</sub><br><sup>**grid_out_total**|<sub>kWh||<sub>sensor|<sub>Huawei Solar|
||<sub>Power_Meter_Exported_Energy_Daily</sub><br><sup>**grid_out**</sup><sub><br>Power_Meter_Exported_Energy_Weekly</sub><br><sup>grid_out_weekly</sup><sub><br>Power_Meter_Exported_Energy_Monthly</sub><br><sup>grid_out_monthly</sup><sub><br>Power_Meter_Exported_Energy_Yearly</sub><br><sup>grid_out_yearly</sup><sub>|<sub>kWh|<sub>= UM(**grid_out_total**)<br>= UM(**[37119]**)|<sub>sensor|<sub>Utility Meter|
|<sub>**37121**|<sub>Power_Meter_Consumption</sub><br><sup>**grid_in_total**|<sub>kWh||<sub>sensor|<sub>Huawei Solar|
||<sub>Power_Meter_Consumption_Energy_Hourly<br>Power_Meter_Consumption_Energy_Daily</sub><br><sup>**grid_in**</sup><br><sub>Power_Meter_Consumption_Energy_Weekly<br>Power_Meter_Consumption_Energy_Monthly<br>Power_Meter_Consumption_Energy_Yearly|<sub>kWh|<sub>= UM(**grid_in_total**)<br>= UM(**[37121]**)|<sub>sensor|<sub>Utility Meter|
|<sub>**37066**|<sub>Batteries_Total_Charge</sub><br><sup>**bat_in_total**|<sub>kWh||<sub>sensor|<sub>Huawei Solar|
||<sub>Batteries_Charge_from_Grid_Energy_Total</sub><br><sup>**inv_in_grid_total**|<sub>kWh|<sub>= integration(inv_in_grid_power, left)<br>= integration(-min(0, inv_active_power), left)<br>= integration(-min(0, [32080]), left)|<sub>sensor|<sub>Integral|
||<sub>Batteries_Charge_from_Grid_Energy_Daily</sub><br><sup>**inv_in_grid**|<sub>kWh|<sub>= UM(inv_in_grid_total)|<sub>sensor|<sub>Utility Meter|
|<sub>**37068**|<sub>Batteries_Total_Discharge</sub><br><sup>**bat_out_total**|<sub>kWh||<sub>sensor|<sub>Huawei Solar|
|<sub>**37015**|<sub>Batteries_Day_Charge</sub><br><sup>**bat_in**|<sub>kWh||<sub>sensor|<sub>Huawei Solar|
||<sub>Batteries_Day_Charge_with_Loss</sub><br><sup>**bat_in_with_loss**|<sub>kWh|<sub>= bat_in + bat_in_loss<br>= [37015] + bat_in_loss|<sub>sensor|<sub>Template|
|<sub>**37017**|<sub>Batteries_Day_Discharge</sub><br><sup>**bat_out**|<sub>kWh||<sub>sensor|<sub>Huawei Solar|
||<sub>Batteries_Day_Discharge_with_Loss</sub><br><sup>**bat_out_with_loss**|<sub>kWh|<sub>= bat_out - bat_out_loss<br>= [37017] - bat_out_loss|<sub>sensor|<sub>Template|
||<sub>Inverter_Loss_Daily</sub><br><sup>**inv_loss**|<sub>kWh|<sub>= bat_in_loss + bat_out_loss<br>= inv_in_solar + inv_in_grid + bat_out - bat_in - inv_out<br>= inv_in_solar + inv_in_grid + [37017] - [37015] - [32114]|<sub>sensor|<sub>Template|
||<sub>Batteries_Charge_Loss_Daily</sub><br><sup>**bat_in_loss**|<sub>kWh|<sub>if([37765] >= 0)<br>= inv_loss - bat_out_loss|<sub>sensor|<sub>Template|
||<sub>Batteries_Discharge_Loss_Daily</sub><br><sup>**bat_out_loss**|<sub>kWh|<sub>if([37765] < 0)<br>= inv_loss - bat_in_loss|<sub>sensor|<sub>Template|
||<sub>House_Consumption_Energy_Total</sub><br><sup>**house_in_total**|<sub>kWh|<sub>= inv_out_total - grid_out_total + grid_in_total - inv_in_grid_total<br>= **[32106] - [37119] + [37121]** - inv_in_grid_total|<sub>sensor|<sub>Template|
||<sub>House_Consumption_Energy_Daily</sub><br><sup>**house_in**</sup><br><sub>House_Consumption_Energy_Weekly<br>House_Consumption_Energy_Monthly<br>House_Consumption_Energy_Yearly|<sub>kWh|<sub>= UM(**house_in_total**)|<sub>sensor|<sub>Utility Meter|
||<sub>House_Consumption_Energy_Daily_Control|<sub>kWh|<sub>= inv_in_solar - bat_in_with_loss - grid_out + grid_in + bat_out_with_loss|<sub>sensor|<sub>Template|
||<sub>House_Consumption_Solar_Energy_Daily</sub><br><sup>**house_in_solar**|<sub>kWh|<sub>= inv_in_solar + inv_in_grid - bat_in_with_loss - grid_out|<sub>sensor|<sub>Template|
||<sub>Inverter_Yield_Self_Use_Total</sub><br><sup>**self_use_total**|<sub>kWh|<sub>= inv_out_total - grid_out_total<br>= **[32106]** - **[37119]**|<sub>sensor|<sub>Template|
||<sub>Inverter_Yield_Self_Use_Daily</sub><br><sup>**self_use**</sup><br><sub>Inverter_Yield_Self_Use_Weekly<br>Inverter_Yield_Self_Use_Monthly<br>Inverter_Yield_Self_Use_Yearly|<sub>kWh|<sub>= UM(**self_use_total**)|<sub>sensor|<sub>Utility Meter|

### Diagnostic

|<sub>Reg|<sub>Entity|<sub>Unit|<sub>Calculation|<sub>Type|<sub>Integration|
| ---:| --- | ---:| --- | --- | --- |
|<sub>**37046**|<sub>Batteries Maximum charge power</sub><br><sup>**bat_rated_charge_power**|<sub>W||<sub>sensor|<sub>Huawei Solar|
|<sub>**37048**|<sub>Batteries Maximum discharge power</sub><br><sup>**bat_rated_discharge_power**|<sub>W||<sub>sensor|<sub>Huawei Solar|
|<sub>**37758**|<sub>Batteries_Rated_Capacity</sub><br><sup>**bat_rated_capacity**|<sub>Wh||<sub>sensor|<sub>Huawei Solar|
|<sub>**37760**|<sub>Batteries_State_of_capacity</sub><br><sup>**bat_soc**|<sub>%||<sub>sensor|<sub>Huawei Solar|
||<sub>Batteries_State_of_Energy</sub><br><sup>**bat_soe**|<sub>kWh|<sub>= **bat_rated_capacity** * **bat_soc** / 100<br>= **[37758]** * **[37760]** / 100|<sub>sensor|<sub>Template|
||<sub>Batteries_Max_End_of_Charge_Energy</sub><br><sup>**bat_max_eoc**|<sub>kWh|<sub>= **bat_rated_capacity** * 1.15<br>= **[37758]** * 1.15|
||<sub>Batteries_End_of_Charge_Energy</sub><br><sup>**bat_eoc**|<sub>kWh|<sub>= **bat_max_eoc** * (1 - **bat_soc** / 100)<br>= **[37758]** * 1.15 * (1 - **[37760]** / 100)|<sub>sensor|<sub>Template|
||<sub>Batteries_End_of_Charge_Time</sub><br><sup>bat_eoc_time|<sub>h|<sub>= **bat_eoc** / **bat_in_power_mean_30min** / 1000|<sub>sensor|<sub>Template|
||<sub>Batteries_End_of_Discharge_Time</sub><br><sup>bat_eod_time|<sub>h|<sub>= **bat_soe** / **bat_out_power_mean_24h** / 1000|<sub>sensor|<sub>Template|
||<sub>House_Self_Sufficiency_Total</sub><br><sup>self_sufficiency_total</sup>|<sub>%|<sub>= **self_use_total** / **house_in_total**|<sub>sensor|<sub>Template|
||<sub>House_Self_Sufficiency_Daily</sub><br><sup>self_sufficiency_daily</sup>|<sub>%|<sub>= **self_use** / **house_in**|<sub>sensor|<sub>Template|
|<sub>32087|<sub>Inverter_Internal_Temperature|<sub>°C||<sub>sensor|<sub>Huawei Solar|
|<sub>30362|<sub>Inverter_Rated_power</sub><br><sup>inv_rated_power|<sub>W||<sub>sensor|<sub>Huawei Solar|
|<sub>30075|<sub>Inverter Max active power</sub><br><sup>inv_max_active_power</sup><br><sub>sensor.inverter_power|<sub>W||<sub>sensor|<sub>Huawei Solar|
||<sub>Inverter_Total_Efficiency</sub><br><sup>inv_efficiency_total|<sub>%|<sub>= inv_out_total / (pv_yield_total + bat_out_total - bat_in_total) * 100<br>= **[32106]** / (**[32108]** + **[37068]** - **[37066]**) * 100|<sub>sensor|<sub>Template|
||<sub>Inverter_Daily_Efficiency</sub><br><sup>inv_efficiency|<sub>%|<sub>= inv_out / (pv_yield + bat_out - bat_in) * 100<br>= **[32114]** / (UM(**[32108]**) + **[37017]** - **[37015]**)|<sub>sensor|<sub>Template|
||<sub>Inverter_Efficiency_Average|<sub>%||

## Energy management

### EMHASS

|<sub>Entity|<sub>Unit|<sub>Calculation|<sub>Type|<sub>Integration|
| --- | ---:| --- | --- | --- |
|<sub>emhass_naive_mpc_optim_forecast</sub><br><sup>emhass_forecast||||<sub>automation|
|<sub>emhass_prediction_horizon</sub><br><sup>emhass_prediction_horizon||<sub>((prediction_end_time_tomorrow - now())/60/30) + 1|<sub>sensor|<sub>template|
|<sub>emhass_forecast_data|||<sub>sensor|<sub>template|
|<sub>emhass_publish_data||||<sub>rest command|
|<sub>emhass_perfect_optim||||<sub>rest command|
|<sub>emhass_dayahead_optim_forecast||||<sub>rest command|
|<sub>emhass_naive_mpc_optim_forecast||||<sub>rest command|
|<sub>emhass_ml_load_forecast_model_fit||||<sub>rest command|
|<sub>emhass_ml_load_forecast_model_predict||||<sub>rest command|
|<sub>emhass_ml_load_forecast_model_tune||||<sub>rest command|
|<sub>p_grid_forecast</sub><br><sup>emhass_grid_active_power_forecast|<sub>W||<sub>sensor|<sub>emhass|
|<sub>p_load_forecast</sub><br><sup>house_power_forecast|<sub>W||<sub>sensor|<sub>emhass|
|<sub>p_hybrid_inverter</sub><br><sup>inv_active_power_forecast|<sub>W||<sub>sensor|<sub>emhass|
|<sub>p_batt_forecast</sub><br><sup>bat_active_power_forecast|<sub>W||<sub>sensor|<sub>emhass|
|<sub>optim_status</sub><br><sup>emhass_optim_status|||<sub>sensor|<sub>emhass|

### HEMS

|<sub>Entity|<sub>Unit|<sub>Calculation|<sub>Type|<sub>Integration|
| --- | ---:| --- | --- | --- |
|<sub>batteries_soc_setpoint_low</sub><br><sup>bat_soc_setpoint_low|<sub>%||<sub>input_number|<sub>helper|
|<sub>batteries_soc_setpoint_neutral</sub><br><sup>bat_soc_setpoint_neutral|<sub>%||<sub>input_number|<sub>helper|
|<sub>batteries_soc_setpoint_high</sub><br><sup>bat_soc_setpoint_high|<sub>%||<sub>input_number|<sub>helper|
|<sub>batteries_soc_setpoint_forcible_charge</sub><br><sup>bat_soc_setpoint_forcible_charge|<sub>%||<sub>input_number|<sub>helper|
|<sub>epexspot_quantile_setpoint_low|||<sub>input_number|<sub>helper|
|<sub>epexspot_quantile_setpoint_neutral|||<sub>input_number|<sub>helper|
|<sub>epexspot_quantile_setpoint_high|||<sub>input_number|<sub>helper|
|<sub>batteries_charge_from_grid</sub><br><sup>inv_in_grid_control|||<sub>binary_sensor|<sub>template|
|<sub>batteries_maximum_charging_power</sub><br><sup>bat_max_charge_power_control|||<sub>binary_sensor|<sub>template|
|<sub>batteries_maximum_discharging_power</sub><br><sup>bat_max_discharge_power_control|||<sub>binary_sensor|<sub>template|
|<sub>batteries_forcible_charge</sub><br><sup>bat_forcible_charge_control|||<sub>binary_sensor|<sub>template|
|<sub>load_forecast_remaining_today_every_minute</sub><br><sup>house_in_forecast|<sub>kWh||<sub>sensor|<sub>template|
|<sub>solcast_forecast_remaining_today_every_minute</sub><br><sup>inv_in_solar_forecast|<sub>kWh||<sub>sensor|<sub>template|

### HEMS Sun (sun2)

|<sub>Entity|<sub>Unit|<sub>Calculation|<sub>Type|<sub>Integration|
| --- | ---:| --- | --- | --- |
|<sub>hems_sun_pv_excess_start_rising_offset</sub><br><sup>pv_excess_start_rising_offset|<sub>%||<sub>input_number|<sub>helper|
|<sub>hems_sun_pv_excess_end_setting_offset</sub><br><sup>pv_excess_end_setting_offset|<sub>%||<sub>input_number|<sub>helper|
|<sub>hems_sun_prediction_end_setting_offset</sub><br><sup>prediction_end_setting_offset|<sub>%||<sub>input_number|<sub>helper|
|<sub>hems_sun_rising</sub><br><sup>rising_time|||<sub>sensor|<sub>sun2|
|<sub>hems_sun_setting</sub><br><sup>setting_time|||<sub>sensor|<sub>sun2|
|<sub>hems_sun_solar_noon</sub><br><sup>solar_noon_time|||<sub>sensor|<sub>sun2|
|<sub>hems_sun_prediction_end</sub><br><sup>prediction_end_time|||<sub>sensor|<sub>template|
|<sub>hems_sun_pv_excess_start</sub><br><sup>pv_excess_start_time|||<sub>sensor|<sub>template|
|<sub>hems_sun_pv_excess_end</sub><br><sup>pv_excess_end_time|||<sub>sensor|<sub>template|

### EPEX Spot data

|<sub>Entity|<sub>Unit|<sub>Calculation|<sub>Type|<sub>Integration|
| --- | ---:| --- | --- | --- |
|<sub>automation.epex_spot_fetch_data</sub><br><sup>epexspot_fetch_data||||<sub>automation|
|<sub>epex_spot_data_update</sub><br><sup>epexspot_data_update|||<sub>binary_sensor|<sub>template|
|<sub>epex_spot_data_price</sub><br><sup>epexspot_price|<sub>EUR/MWh||<sub>sensor|<sub>template|
|<sub>epex_spot_data_price_3</sub><br><sup>epexspot_price_1|<sub>EUR/MWh||<sub>sensor|<sub>epexspot|
|<sub>epex_spot_data_price_1</sub><br><sup>epexspot_price_2|<sub>EUR/MWh||<sub>sensor|<sub>epexspot|
|<sub>epex_spot_data_price_2</sub><br><sup>epexspot_price_3|<sub>EUR/MWh||<sub>sensor|<sub>epexspot|
|<sub>epex_spot_data_net_price</sub><br><sup>epexspot_net_price|<sub>ct/kWh||<sub>sensor|<sub>template|
|<sub>epex_spot_data_net_price_3</sub><br><sup>epexspot_net_price_1|<sub>ct/kWh||<sub>sensor|<sub>epexspot|
|<sub>epex_spot_data_net_price_1</sub><br><sup>epexspot_net_price_2|<sub>ct/kWh||<sub>sensor|<sub>epexspot|
|<sub>epex_spot_data_net_price_2</sub><br><sup>epexspot_net_price_3|<sub>ct/kWh||<sub>sensor|<sub>epexspot|
|<sub>epex_spot_data_rank</sub><br><sup>epexspot_rank|||<sub>sensor|<sub>template|
|<sub>epex_spot_data_rank_3</sub><br><sup>epexspot_rank_1|||<sub>sensor|<sub>epexspot|
|<sub>epex_spot_data_rank_1</sub><br><sup>epexspot_rank_2|||<sub>sensor|<sub>epexspot|
|<sub>epex_spot_data_rank_2</sub><br><sup>epexspot_rank_3|||<sub>sensor|<sub>epexspot|
|<sub>epex_spot_data_quantile</sub><br><sup>epexspot_quantile|||<sub>sensor|<sub>template|
|<sub>epex_spot_data_quantile_3</sub><br><sup>epexspot_quantile_1|||<sub>sensor|<sub>epexspot|
|<sub>epex_spot_data_quantile_1</sub><br><sup>epexspot_quantile_2|||<sub>sensor|<sub>epexspot|
|<sub>epex_spot_data_quantile_2</sub><br><sup>epexspot_quantile_3|||<sub>sensor|<sub>epexspot|

### Solcast PV forecast

|<sub>Entity|<sub>Unit|<sub>Calculation|<sub>Type|<sub>Integration|
| --- | ---:| --- | --- | --- |
|<sub>solcast_pv_forecast_prognose_heute</sub><br><sup>solcast_forecast_today|<sub>kWh||<sub>sensor|<sub>solcast|
|<sub>solcast_pv_forecast_prognose_fur_morgen</sub><br><sup>solcast_forecast_tomorrow|<sub>kWh||<sub>sensor|<sub>solcast|
|<sub>solcast_pv_forecast_zuletzt_abgefragte_api</sub><br><sup>solcast_poll|||<sub>sensor|<sub>solcast|
|<sub>solcast_pv_forecast_api_limit</sub><br><sup>solcast_api_limit|||<sub>sensor|<sub>solcast|
|<sub>solcast_pv_forecast_verwendete_api</sub><br><sup>solcast_api_used|||<sub>sensor|<sub>solcast|
|<sub>solcast_pv_forecast_api_update</sub><br><sup>solcast_api_update||||<sub>automation|
|<sub>solcast_pv_forecast_api_update</sub><br><sup>solcast_api_update_control|||<sub>sensor|<sub>template|

### SG-Ready controller

|<sub>Entity|<sub>Unit|<sub>Calculation|<sub>Type|<sub>Integration|
| --- | ---:| --- | --- | --- |
|<sub>406_wp_sg_ready_evu</sub><br><sup>sg_ready_hp_lock|||<sub>switch|<sub>shelly|
|<sub>406_wp_sg_ready_pv_ma</sub><br><sup>sg_ready_pv_excess|||<sub>switch|<sub>shelly|
|<sub>sg_ready_mode|||<sub>sensor|<sub>template|

### Tibber billing

|<sub>Entity|<sub>Unit|<sub>Calculation|<sub>Type|<sub>Integration|
| --- | ---:| --- | --- | --- |
|<sub>tibber_prices|<sub>EUR||<sub>sensor|<sub>rest|
|<sub>tibber_electricity_spot_price|<sub>EUR||<sub>sensor|<sub>rest|
|<sub>tibber_hourly_cost|<sub>EUR||<sub>sensor|<sub>rest|
|<sub>tibber_daily_cost|<sub>EUR||<sub>sensor|<sub>rest|
|<sub>tibber_monthly_cost|<sub>EUR||<sub>sensor|<sub>rest|
|<sub>tibber_yearly_cost|<sub>EUR||<sub>sensor|<sub>rest|
|<sub>tibber_strompreisentwicklung_website_text|||<sub>sensor|<sub>multiscrape|
|<sub>tibber_basic_fee_monthly|<sub>€||<sub>input_number|<sub>helper|
|<sub>tibber_grid_usage_fee_daily|<sub>€||<sub>input_number|<sub>helper|
|<sub>tibber_electricity_meter_fee_daily|<sub>€||<sub>input_number|<sub>helper|
|<sub>tibber_vat_rate|||<sub>input_number|<sub>helper|
|<sub>tibber_hourly_cost_total|<sub>EUR||<sub>sensor|<sub>template|
|<sub>tibber_daily_cost_total|<sub>EUR||<sub>sensor|<sub>template|
|<sub>tibber_monthly_cost_total|<sub>EUR||<sub>sensor|<sub>template|
|<sub>tibber_yearly_cost_total|<sub>EUR||<sub>sensor|<sub>template|
|<sub>tibber_hourly_cost_statistics|<sub>EUR||<sub>sensor|<sub>template|
|<sub>tibber_daily_cost_statistics|<sub>EUR||<sub>sensor|<sub>template|
|<sub>tibber_monthly_cost_statistics|<sub>EUR||<sub>sensor|<sub>template|
|<sub>tibber_yearly_cost_statistics|<sub>EUR||<sub>sensor|<sub>template|
