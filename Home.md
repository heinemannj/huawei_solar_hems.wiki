# Welcome to the "Huawei Solar HEMS" Wiki!

Please note that the provided custom template sensors are based on a setup with one inverter and two batteries. This is reflected throughout the [README](https://github.com/heinemannj/huawei_solar_hems/blob/main/README.md) and these Wiki Pages.

# Flows, Definitions and Calculations

The diagram and the table below shows the definitions and calculations used for the power- and energy flows between the Solar PV, House, Batteries, and Grid.
These definitions are used in the naming convention of the custom template sensors included in the "Huawei Solar HEMS packages".

| Dashboard: Level 6                                                                              |
| ----------------------------------------------------------------------------------------------- |
| ![Dashboard-6](https://github.com/heinemannj/huawei_solar_ems/blob/main/assets/dashboard-6.png) |

|<sup>Address  |<sup>Sensor                                  |<sup>Unit|<sup>Calculation                                                                |<sup>Note          |<sup>Usage|
| -------:| -------------------------------------- | --:| ------------------------------------------------------------------------- | --------------- | ------ |
|<sup>**32064**|<sup>Inverter_Input_Power                    |<sup>W   |                                                                           |<sup>In(+)          |<sup>Power&#160;Flows&#160;(Now)|
|         |<sup>**Inverter_Input_Power_Corrected**      |<sup>W   |<sup>= [32064] * n                                                    |<sup>In(+)          ||
|<sup>**32080**|<sup>**Inverter_Active_Power**               |<sup>W   |                                                                           |<sup>In(-)<br>Out(+)||
|<sup>37765    |<sup>Battery_Charge_Discharge_Power          |<sup>W   |                                                                           |<sup>In(+)<br>Out(-)||
|         |<sup>Battery_Charge_Discharge_Power_with_Loss|<sup>W   |<sup>= [32064] * n - [32080]                                                    |<sup>In(+)<br>Out(-)||
|<sup>**37113**|<sup>**Power_Meter_Active_Power**            |<sup>W   |                                                                           |<sup>In(-)<br>Out(+)||
|         |<sup>House_Consumption_Power                 |<sup>W   |<sup>= [32064] - **(** [32064] - [32080] **)** - [37113]<br>= [32080] - [37113] |<sup>In(+)          ||
|         |                                        |    |                                                                           |               ||
|         |<sup>Solar_Yield_not_Corrected               |<sup>kWh |<sup>= Riemann_Integration( [32064] )                                           |               ||
|         |<sup>Solar_Yield                             |<sup>kWh |<sup>= Riemann_Integration( [32064] * n )                                       |               ||
|         |<sup>~FusionSolar_Yield_Total~               |<sup>kWh |<sup>= [32106] + [37066] - [37068]                                              |               ||
|         |<sup>~FusionSolar_Yield_Daily~               |<sup>kWh |<sup>= [32114] + [37015] - [37017]                                              |               ||
|<sup>**32106**|<sup>**Inverter_Total_Yield**                |<sup>kWh |                                                                           |               ||
|<sup>32114    |<sup>Inverter_Daily_Yield                    |<sup>kWh |                                                                           |               ||
|<sup>**37119**|<sup>**Power_Meter_Exported**                |<sup>kWh |                                                                           |               ||
|<sup>**37121**|<sup>**Power_Meter_Consumption**             |<sup>kWh |                                                                           |               ||
|<sup>37066    |<sup>Battery_Total_Charge                    |<sup>kWh |                                                                           |               ||
|<sup>37068    |<sup>Battery_Total_Discharge                 |<sup>kWh |                                                                           |               ||
|<sup>37015    |<sup>Battery_Day_Charge                      |<sup>kWh |                                                                           |               ||
|         |<sup>Battery_Day_Charge_with_Loss            |<sup>kWh |<sup>= [37015] + bat_in_loss                                                    |               ||
|<sup>37017    |<sup>Battery_Day_Discharge                   |<sup>kWh |                                                                           |               ||
|         |<sup>Battery_Day_Discharge_with_Loss         |<sup>kWh |<sup>= [37017] - bat_out_loss                                                   |               ||
|         |<sup>Inverter_Loss_Daily                     |<sup>kWh |<sup>= bat_in_loss + bat_out_loss<br>= Solar_Yield + [37017] - [37015] - [32114]|               ||
|         |<sup>House_Consumption_Energy_Total          |<sup>kWh |<sup>= [32106] + [37121] - [37119]                                              |               ||
|         |<sup>Solar_Yield_Self_Use_Total              |<sup>kWh |<sup>= [32106] - [37119]                                                        |               ||
|         |                                        |    |                                                                           |               ||
|<sup>37004    |<sup>Battery_State_of_Capacity               |<sup>%   |                                                                           |               ||
|         |<sup>Solar_Yield_Self_Sufficiency_Total      |<sup>%   |<sup>=&#160;Solar_Yield_Self_Use_Total&#160;/&#160;House_Consumption_Energy_Total<br>= ( [32106] - [37119] ) / ( [32106] + [37121] - [37119] )                                                                           |               ||
