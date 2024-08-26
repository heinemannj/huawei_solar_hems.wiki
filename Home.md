# Welcome to the "Huawei Solar HEMS" Wiki!

Please note that the provided custom template sensors are based on a setup with one inverter and two batteries. This is reflected throughout the [README](https://github.com/heinemannj/huawei_solar_hems/blob/main/README.md) and these Wiki Pages.

# Overview

![image](https://github.com/wlcrs/huawei_solar/assets/3251642/227ac480-57c8-4ce5-8438-0b672f43bffa)

# Flows, Definitions and Calculations

The diagram and the table below shows the definitions and calculations used for the power- and energy flows between the Solar PV, House, Batteries, and Grid. These definitions are used in the naming convention of the custom template sensors included in the "Huawei Solar HEMS packages".

| Dashboard: Level 6|
| -----------------------------------------------------------------------------------------------|
| ![Dashboard-6](https://github.com/heinemannj/huawei_solar_ems/blob/main/assets/dashboard-6.png)|

|<sub>Reg|<sub>Sensor|<sub>Unit|<sub>Calculation|<sub> Note|<sub>Usage by|
| ------:| --------- | -------:| -------------- | --------:| -------- |
|<sub>**32016**|<sub>Inverter_PV_1_Voltage|<sub>V||||
|<sub>**32017**|<sub>Inverter_PV_1_Current|<sub>A||||
||<sub>Inverter_PV_1_Power|<sub>W|<sub>= **[32016] * [32017]**|<sub>In(+)||
|<sub>**32018**|<sub>Inverter_PV_2_Voltage|<sub>V||||
|<sub>**32019**|<sub>Inverter_PV_2_Current|<sub>A||||
||<sub>Inverter_PV_2_Power|<sub>W|<sub>= **[32018] * [32019]**|<sub>In(+)||
||<sub>Inverter_PV_Power<br>**pv_power**|<sub>W|<sub>= pv_1_power * pv_2_power<br>= **[32016] * [32017]** + **[32018] * [32019]**|<sub>In(+)||
|<sub>**32064**|<sub>**Inverter_Input_Power**<br>inv_in_power|<sub>W||<sub>In(+)|<sub>Power&#160;Flows&#160;(Now)<br>Diagnostic&#160;-&#160;Inverter|
||<sub>~Inverter_Input_Power_Corrected<sup> 1~|<sub>W|~<sub>= [32064]*n~|<sub>In(+)||
|<sub>**32080**|<sub>**Inverter_Active_Power**<br>inv_active_power|<sub>W||<sub>In(-)<br>Out(+)||
|<sub>37765|<sub>~Batteries_Charge_Discharge_Power~|<sub>W|<sub>= bat_active_power<br>= inv_in_power - inv_active_power|<sub>In(+)<br>Out(-)||
||<sub>**Batteries_Active_Power**<br>bat_active_power|<sub>W|<sub>= inv_in_power - inv_active_power<br>**= [32064] - [32080]**|<sub>In(+)<br>Out(-)|<sub>Power&#160;Flows&#160;(Now)<br>Inverter - Loss (Today)|
||<sub>Batteries_Charge_Power|<sub>W|<sub>= max(0, **[32064] - [32080]**)|<sub>In(+)||
||<sub>Batteries_Charge_Power_Average_last_30mins|<sub>W|<sub>= statistics(max(0, **[32064] - [32080]**, mean, 0.5h)|<sub>In(+)||
||<sub>Batteries_Charge_from_Grid_Power<br>inv_in_grid_power|<sub>W|<sub>= -min(0, inv_active_power)<br>= -min(0, **[32080]**)|<sub>In(+)||
||<sub>Batteries_Discharge_Power|<sub>W|<sub>= -min(0, **[32064] - [32080]**)|<sub>Out(+)||
||<sub>Batteries_Discharge_Power_Average_last_24h|<sub>W|<sub>= statistics(-min(0, **[32064] - [32080]**), mean, 24h)|<sub>Out(+)||
|<sub>**37113**|<sub>**Power_Meter_Active_Power**<br>pm_active_power|<sub>W||<sub>In(-)<br>Out(+)|<sub>Power&#160;Flows&#160;(Now)|
||<sub>Grid_Import_Power|<sub>W|<sub>= -min(0, **[37113]**)|<sub>In(+)||
||<sub>Grid_Export_Power|<sub>W|<sub>= max(0, **[37113]**)|<sub>Out(+)||
||<sub>**House_Consumption_Power**|<sub>W|<sub>= inv_in_power - bat_active_power - pm_active_power<br>= inv_in_power - (inv_in_power - inv_active_power) - pm_active_power<br>= inv_active_power - pm_active_power<br>= **[32080] - [37113]**|<sub>In(+)|<sub>Power&#160;Flows&#160;(Now)|
|||||||
|<sub>**32108**|<sub>Inverter_Total_DC_Input_Energy<br>**PV_Yield**|<sub>kWh|<sub>= pv_yield_strings|||
||<sub>PV_Yield_Quarter_Hourly<br>PV_Yield_Hourly<br>PV_Yield_Daily|<sub>kWh|<sub>= UM(pv_yield)<br>= UM(**[32108]**)|||
||<sub>**PV_Yield_Strings**|<sub>kWh|<sub>= integration(pv_power, left)<br>= integration(**[32016] * [32017] + [32018] * [32019]**, left)|||
||<sub>PV_Yield_Strings_Quarter_Hourly<br>PV_Yield_Strings_Hourly<br>PV_Yield_Strings_Daily|<sub>kWh|<sub>= UM(**pv_yield_strings**)|||
||<sub>**Solar_Yield <sup>3**<br>inv_in_solar|<sub>kWh|<sub>= integration(inv_in_power, left)<br>= integration(**[32064]**, left)|||
||<sub>Solar_Yield_Quarter_Hourly<br>Solar_Yield_Hourly<br>Solar_Yield_Daily|<sub>kWh|<sub>= UM(**[**<sup>3 </sup>**solar_yield]**)||<sub>Energy&#160;Flows&#160;(Now)<br>Solar&#160;Yield&#160;-&#160;Usage&#160;(Today)<br>Inverter - Input/Output (Today)|
||<sub>~FusionSolar_Yield_Total~|<sub>kWh|<sub>= inv_out + Batteries_Total_Charge - Batteries_Total_Discharge<br>= [32106] + [37066] - [37068]|||
||<sub>~FusionSolar_Yield_Daily~|<sub>kWh|<sub>= [32114] + [37015] - [37017]|||
|<sub>**32106**|<sub>**Inverter_Total_Yield**<br>inv_out|<sub>kWh||||
||<sub>Inverter_Yield_Quarter_Hourly<br>Inverter_Yield_Hourly<br>Inverter_Yield_Weekly<br>Inverter_Yield_Monthly<br>Inverter_Yield_Yearly|<sub>kWh|<sub>= UM(**[32106]**)|||
|<sub>**32114**|<sub>**Inverter_Daily_Yield**|<sub>kWh|||<sub>Inverter - Input/Output (Today)|
|<sub>**37119**|<sub>**Power_Meter_Exported**<br>grid_out|<sub>kWh||||
||<sub>Power_Meter_Exported_Energy_Daily<br>Power_Meter_Exported_Energy_Weekly<br>Power_Meter_Exported_Energy_Monthly<br>Power_Meter_Exported_Energy_Yearly|<sub>kWh|<sub>= UM(**[37119]**)||<sub>Energy&#160;Flows&#160;(Now)<br>Solar&#160;Yield&#160;-&#160;Usage&#160;(Today)|
|<sub>**37121**|<sub>**Power_Meter_Consumption**<br>grid_in|<sub>kWh||||
||<sub>Power_Meter_Consumption_Energy_Hourly<br>Power_Meter_Consumption_Energy_Daily<br>Power_Meter_Consumption_Energy_Weekly<br>Power_Meter_Consumption_Energy_Monthly<br>Power_Meter_Consumption_Energy_Yearly|<sub>kWh|<sub>= UM(**[37121]**)||<sub>Energy&#160;Flows&#160;(Now)<br>House&#160;-&#160;Consumption&#160;(Today)|
|<sub>37066|<sub>Batteries_Total_Charge|<sub>kWh||||
||<sub>Batteries_Charge_from_Grid_Energy_Total<br>inv_in_grid|<sub>kWh|<sub>=&#160;integration(inv_in_grid_power, left)|||
||<sub>Batteries_Charge_from_Grid_Energy_Daily|<sub>kWh|<sub>= UM(inv_in_grid)|||
|<sub>37068|<sub>Batteries_Total_Discharge|<sub>kWh||||
|<sub>37015|<sub>Batteries_Day_Charge|<sub>kWh|||<sub>Inverter - Input/Output (Today)|
||<sub>Batteries_Day_Charge_with_Loss<br>bat_in|<sub>kWh|<sub>= [37015] + <sup>5 </sup>bat_in_loss||<sub>Energy&#160;Flows&#160;(Now)<br>Solar&#160;Yield&#160;-&#160;Usage&#160;(Today)|
|<sub>37017|<sub>Batteries_Day_Discharge|<sub>kWh|||<sub>Inverter - Input/Output (Today)|
||<sub>Batteries_Day_Discharge_with_Loss<br>bat_out|<sub>kWh|<sub>= [37017] - <sup>6 </sup>bat_out_loss||<sub>Energy&#160;Flows&#160;(Now)<br>House&#160;-&#160;Consumption&#160;(Today)|
||<sub>Inverter_Loss_Daily <sup>4|<sub>kWh|<sub>= <sup>5 </sup>bat_in_loss + <sup>6 </sup>bat_out_loss<br>= Solar_Yield_Daily + [37017] - [37015] - [32114]||<sub>Inverter - Loss (Today)<br>Inverter - Input/Output (Today)|
||<sub>Batteries_Charge_Loss_Daily <sup>5</sup><br>bat_in_loss|<sub>kWh|<sub>if([37765] >= 0)<br>= <sup>4 </sup>inverter_loss - <sup>6 </sup>bat_out_loss||<sub>Inverter - Loss (Today)|
||<sub>Batteries_Discharge_Loss_Daily <sup>6</sup><br>bat_out_loss|<sub>kWh|<sub>if([37765] < 0)<br>= <sup>4 </sup>inverter_loss - <sup>5 </sup>bat_in_loss||<sub>Inverter - Loss (Today)|
||<sub>**House_Consumption_Energy_Total**<br>house_in|<sub>kWh|<sub>= inv_out + grid_in - gid_out - inv_in_grid<br>= **[32106] + [37121] - [37119]** - inv_in_grid|||
||<sub>House_Consumption_Energy_Weekly<br>House_Consumption_Energy_Monthly<br>House_Consumption_Energy_yearly|<sub>kWh|<sub>= UM(house_in)|||
||<sub>**House_Consumption_Energy_Daily**|<sub>kWh|<sub>= **[32114]** + UM(**[37121]**) - UM(**[37119]** - UM(inv_in_grid) )||<sub>Energy&#160;Flows&#160;(Now)<br>House&#160;-&#160;Consumption&#160;(Today)|
||<sub>House_Consumption_Solar_Energy_Daily<br>house_consumption_solar|<sub>kWh|<sub>= inv_in_solar + inv_in_grid - bat_in - grid_out||<sub>Solar&#160;Yield&#160;-&#160;Usage&#160;(Today)|
||<sub>Solar_Yield_Self_Use_Total<br>Inverter_Yield_Self_Use_Total|<sub>kWh|<sub>= inv_out - gid_out - inv_in_grid<br>= **[32106]** - **[37119]** - inv_in_grid||<sub>Solar&#160;Yield&#160;-&#160;Self&#160;Use|
||<sub>Inverter_Yield_Self_Use_Daily|<sub>kWh|<sub>= **[32114]** - UM(**[37119]**) - UM(inv_in_grid)||<sub>Solar&#160;Yield&#160;-&#160;Self&#160;Use|
|||||||
|<sub>**37760**|<sub>Batteries_State_of_Capacity<br>bat_soc|<sub>%|||<sub>Diagnostic&#160;-&#160;Batteries|
|<sub>**37758**|<sub>Batteries_Rated_Capacity|<sub>Wh||||
||<sub>Batteries_Rated_Charge_Energy|<sub>kWh|<sub>= **[37758]** * 1.15|||
||<sub>Batteries_State_of_Capacity_Energy<br>bat_soc_energy|<sub>kWh|<sub>= **[37758]** * 1.15 * **[37760]** / 100||<sub>Diagnostic - Batteries|
||<sub>Batteries_State_of_Capacity_remaining_Charge_Energy|<sub>kWh|<sub>= **[37758]** * 1.15 * (1 - **[37760]** / 100)||<sub>Diagnostic - Batteries|
||<sub>Batteries_State_of_Capacity_remaining_Charge_Time|<sub>h|<sub>= bat_soc_energy_remaining / bat_charge_power_average_last_30mins / 1000||<sub>Diagnostic - Batteries|
||<sub>Batteries_State_of_Capacity_remaining_Discharge_Time|<sub>h|<sub>= bat_soc_energy / bat_discharge_power_average_last_24h / 1000||<sub>Diagnostic - Batteries|
||<sub>Solar_Yield_Self_Sufficiency_Total<br>House_Self_Sufficiency_Total|<sub>%|<sub>=&#160;self_use&#160;/&#160;house_in<br>= ( inv_out - gid_out - inv_in_grid ) / ( inv_out + grid_in - gid_out - inv_in_grid )<br>=&#160;(&#160;**[32106]**&#160;-&#160;**[37119]**&#160; - inv_in_grid )&#160;/&#160;(&#160;**[32106]**&#160;+&#160;**[37121]**&#160;-&#160;**[37119]** - inv_in_grid&#160;)||<sub>Solar&#160;Yield&#160;-&#160;Self&#160;Sufficiency|
||<sub>House_Self_Sufficiency_Daily|<sub>%|<sub>= ( **[32114]** - UM(**[37119]**) - inv_in_grid ) / ( **[32114]** + UM(**[37121]**) - UM(**[37119]**) - UM(inv_in_grid) )||<sub>Solar&#160;Yield&#160;-&#160;Self&#160;Sufficiency|
|<sub>32087|<sub>Inverter_Internal_Temperature|<sub>%|||<sub>Diagnostic&#160;-&#160;Inverter|
||<sub>Inverter_Efficiency_Daily|<sub>%|||<sub>Diagnostic&#160;-&#160;Inverter|
||<sub>Inverter_Efficiency_Average|<sub>%|||<sub>Diagnostic&#160;-&#160;Inverter|
