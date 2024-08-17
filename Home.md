# Welcome to the "Huawei Solar HEMS" Wiki!

Please note that the provided custom template sensors are based on a setup with one inverter and two batteries. This is reflected throughout the [README](https://github.com/heinemannj/huawei_solar_hems/blob/main/README.md) and these Wiki Pages.

# Flows, Definitions and Calculations

The diagram and the table below shows the definitions and calculations used for the power- and energy flows between the Solar PV, House, Batteries, and Grid.
These definitions are used in the naming convention of the custom template sensors included in the "Huawei Solar HEMS packages".

| Dashboard: Level 6|
| -----------------------------------------------------------------------------------------------|
| ![Dashboard-6](https://github.com/heinemannj/huawei_solar_ems/blob/main/assets/dashboard-6.png)|

|<sub>Reg|<sub>Sensor|<sub>Unit|<sub>Calculation|<sub> Note|<sub>Usage|
| ------:| --------- | -------:| -------------- | --------:| -------- |
|<sub>**32064**|<sub>Inverter_Input_Power|<sub>W||<sub>In(+)|<sub>Power&#160;Flows&#160;(Now)|
||<sub>**Inverter_Input_Power_Corrected**|<sub>W|<sub>= [32064] * n|<sub>In(+)||
|<sub>**32080**|<sub>**Inverter_Active_Power**|<sub>W||<sub>In(-)<br>Out(+)||
|<sub>37765|<sub>Battery_Charge_Discharge_Power|<sub>W||<sub>In(+)<br>Out(-)||
||<sub>Battery_Charge_Discharge_Power_with_Loss|<sub>W|<sub>= [32064] * n - [32080]|<sub>In(+)<br>Out(-)||
|<sub>**37113**|<sub>**Power_Meter_Active_Power**|<sub>W||<sub>In(-)<br>Out(+)||
||<sub>House_Consumption_Power|<sub>W|<sub>= [32064] - **(** [32064] - [32080] **)** - [37113]<br>= [32080] - [37113]|<sub>In(+)||
|||||||
||<sub>Solar_Yield_not_Corrected|<sub>kWh|<sub>= Riemann_Integration( [32064] )|||
||<sub>Solar_Yield|<sub>kWh|<sub>= Riemann_Integration( [32064] * n )|||
||<sub>~FusionSolar_Yield_Total~|<sub>kWh|<sub>= [32106] + [37066] - [37068]|||
||<sub>~FusionSolar_Yield_Daily~|<sub>kWh|<sub>= [32114] + [37015] - [37017]|||
|<sub>**32106**|<sub>**Inverter_Total_Yield**|<sub>kWh||||
|<sub>32114|<sub>Inverter_Daily_Yield|<sub>kWh||||
|<sub>**37119**|<sub>**Power_Meter_Exported**|<sub>kWh||||
|<sub>**37121**|<sub>**Power_Meter_Consumption**|<sub>kWh||||
|<sub>37066|<sub>Battery_Total_Charge|<sub>kWh||||
|<sub>37068|<sub>Battery_Total_Discharge|<sub>kWh||||
|<sub>37015|<sub>Battery_Day_Charge|<sub>kWh||||
||<sub>Battery_Day_Charge_with_Loss|<sub>kWh|<sub>= [37015] + bat_in_loss|||
|<sub>37017|<sub>Battery_Day_Discharge|<sub>kWh||||
||<sub>Battery_Day_Discharge_with_Loss|<sub>kWh|<sub>= [37017] - bat_out_loss|||
||<sub>Inverter_Loss_Daily|<sub>kWh|<sub>= bat_in_loss + bat_out_loss<br>= Solar_Yield + [37017] - [37015] - [32114]|||
||<sub>House_Consumption_Energy_Total <sup>1|<sub>kWh|<sub>= [32106] + [37121] - [37119]|||
||<sub>Solar_Yield_Self_Use_Total <sup>2|<sub>kWh|<sub>= [32106] - [37119]|||
|||||||
|<sub>37004|<sub>Battery_State_of_Capacity|<sub>%||||
||<sub>Solar_Yield_Self_Sufficiency_Total|<sub>%|<sub>=&#160;<sup>2 </sup>Self_Use&#160;/&#160;<sup>1 </sup>House_Consumption<br>= ( [32106] - [37119] ) / ( [32106] + [37121] - [37119] )|||
