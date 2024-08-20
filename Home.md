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
|<sub>**32064**|<sub>**Inverter_Input_Power**|<sub>W||<sub>In(+)|<sub>Power&#160;Flows&#160;(Now)<br>Diagnostic&#160;-&#160;Inverter|
||<sub>~Inverter_Input_Power_Corrected~|<sub>W|<sub>= [32064] * n|<sub>In(+)||
|<sub>**32080**|<sub>**Inverter_Active_Power**|<sub>W||<sub>In(-)<br>Out(+)||
|<sub>37765|<sub>Batteries_Charge_Discharge_Power|<sub>W||<sub>In(+)<br>Out(-)|<sub>Inverter - Loss (Today)|
||<sub>**Batteries_Charge_Discharge_Power_with_Loss**|<sub>W|<sub>= [32064] - [32080]|<sub>In(+)<br>Out(-)|<sub>Power&#160;Flows&#160;(Now)|
|<sub>**37113**|<sub>**Power_Meter_Active_Power**|<sub>W||<sub>In(-)<br>Out(+)|<sub>Power&#160;Flows&#160;(Now)|
||<sub>**House_Consumption_Power**|<sub>W|<sub>= [32064] - **(** [32064] - [32080] **)** - [37113]<br>= [32080] - [37113]|<sub>In(+)|<sub>Power&#160;Flows&#160;(Now)|
||<sub>**Batteries_Charge_from_Grid_Power_with_Loss**|<sub>W|<sub>if([32080] < 0)<br>= - [32080]|<sub>In(+)||
|||||||
|<sub>**32108**|<sub>Inverter_Total_DC_Input_Energy<br>**Solar_Yield_Total <sup>1**|<sub>kWh||||
||<sub>Solar_Yield_Daily|<sub>kWh|<sub>= UM[32108]||<sub>Energy&#160;Flows&#160;(Now)<br>Solar&#160;Yield&#160;-&#160;Usage&#160;(Today)<br>Inverter - Input/Output (Today)|
||<sub>~Solar_Yield_not_Corrected~|<sub>kWh|<sub>= Riemann_Integration( [32064] )|||
||<sub>~Solar_Yield~|<sub>kWh|<sub>= Riemann_Integration( [32064] * n )|||
||<sub>~FusionSolar_Yield_Total~|<sub>kWh|<sub>= [32106] + [37066] - [37068]|||
||<sub>~FusionSolar_Yield_Daily~|<sub>kWh|<sub>= [32114] + [37015] - [37017]|||
|<sub>**32106**|<sub>**Inverter_Total_Yield**|<sub>kWh||||
|<sub>32114|<sub>Inverter_Daily_Yield|<sub>kWh|||<sub>Inverter - Input/Output (Today)|
|<sub>**37119**|<sub>**Power_Meter_Exported**|<sub>kWh||||
||<sub>Power_Meter_Exported_Energy_Daily|<sub>kWh|<sub>= UM[37119]||<sub>Energy&#160;Flows&#160;(Now)<br>Solar&#160;Yield&#160;-&#160;Usage&#160;(Today)|
|<sub>**37121**|<sub>**Power_Meter_Consumption**|<sub>kWh||||
||<sub>Power_Meter_Consumption_Energy_Daily|<sub>kWh|<sub>= UM[37121]||<sub>Energy&#160;Flows&#160;(Now)<br>House&#160;-&#160;Consumption&#160;(Today)|
|<sub>37066|<sub>Batteries_Total_Charge|<sub>kWh||||
|<sub>37068|<sub>Batteries_Total_Discharge|<sub>kWh||||
|<sub>37015|<sub>Batteries_Day_Charge|<sub>kWh|||<sub>Inverter - Input/Output (Today)|
||<sub>Batteries_Day_Charge_with_Loss|<sub>kWh|<sub>= [37015] + <sup>3 </sup>bat_in_loss||<sub>Energy&#160;Flows&#160;(Now)<br>Solar&#160;Yield&#160;-&#160;Usage&#160;(Today)|
|<sub>37017|<sub>Batteries_Day_Discharge|<sub>kWh|||<sub>Inverter - Input/Output (Today)|
||<sub>Batteries_Day_Discharge_with_Loss|<sub>kWh|<sub>= [37017] - <sup>4 </sup>bat_out_loss||<sub>Energy&#160;Flows&#160;(Now)<br>House&#160;-&#160;Consumption&#160;(Today)|
||<sub>Inverter_Loss_Daily <sup>2|<sub>kWh|<sub>= <sup>3 </sup>bat_in_loss + <sup>4 </sup>bat_out_loss<br>= UM[32108] + [37017] - [37015] - [32114]||<sub>Inverter - Loss (Today)<br>Inverter - Input/Output (Today)|
||<sub>Batteries_Charge_Loss_Daily <sup>3|<sub>kWh|<sub>if([37765] >= 0)<br>= <sup>2 </sup>inverter_loss - <sup>4 </sup>bat_out_loss||<sub>Inverter - Loss (Today)|
||<sub>Batteries_Discharge_Loss_Daily <sup>4|<sub>kWh|<sub>if([37765] < 0)<br>= <sup>2 </sup>inverter_loss - <sup>3 </sup>bat_in_loss||<sub>Inverter - Loss (Today)|
||<sub>House_Consumption_Energy_Total <sup>5|<sub>kWh|<sub>= [32106] + [37121] - [37119]|||
||<sub>House_Consumption_Energy_Daily|<sub>kWh|<sub>= [32114] + UM[37121] - UM[37119]||<sub>Energy&#160;Flows&#160;(Now)<br>House&#160;-&#160;Consumption&#160;(Today)|
||<sub>House_Consumption_Solar_Energy_Daily|<sub>kWh|<sub>= UM[32108] - [37015] - <sup>3 </sup>bat_in_loss - UM[37119]||<sub>Solar&#160;Yield&#160;-&#160;Usage&#160;(Today)|
||<sub>Solar_Yield_Self_Use_Total <sup>6|<sub>kWh|<sub>= [32106] - [37119]||<sub>Solar&#160;Yield&#160;-&#160;Self&#160;Use|
|||||||
|<sub>37004|<sub>Batteries_State_of_Capacity|<sub>%|||<sub>Diagnostic&#160;-&#160;Battery|
||<sub>Solar_Yield_Self_Sufficiency_Total|<sub>%|<sub>=&#160;<sup>6 </sup>Self_Use&#160;/&#160;<sup>5 </sup>House_Consumption<br>= ( [32106] - [37119] ) / ( [32106] + [37121] - [37119] )||<sub>Solar&#160;Yield&#160;-&#160;Self&#160;Sufficiency|
|<sub>32087|<sub>Inverter_Internal_Temperature|<sub>%|||<sub>Diagnostic&#160;-&#160;Inverter|
