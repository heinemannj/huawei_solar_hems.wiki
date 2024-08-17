# Welcome to the "Huawei Solar HEMS" Wiki!

Please note that the provided custom template sensors are based on a setup with one inverter and two batteries. This is reflected throughout the [README](https://github.com/heinemannj/huawei_solar_hems/blob/main/README.md) and these Wiki Pages.

# Flows, Definitions and Calculations

The diagram and the table below shows the definitions and calculations used for the power- and energy flows between the Solar PV, House, Batteries, and Grid.
These definitions are used in the naming convention of the custom template sensors included in the "Huawei Solar HEMS packages".

| Dashboard: Level 6                                                                              |
| ----------------------------------------------------------------------------------------------- |
| ![Dashboard-6](https://github.com/heinemannj/huawei_solar_ems/blob/main/assets/dashboard-6.png) |

|Address  |Sensor                                  |Unit|Calculation                                                                |Note          |Usage|
| -------:| -------------------------------------- | --:| ------------------------------------------------------------------------- | --------------- | ------ |
|**32064**|<sup>Inverter_Input_Power                    |W   |                                                                           |In(+)          |Power&#160;Flows&#160;(Now)|
|         |<sup>**Inverter_Input_Power_Corrected**      |W   |<sup>= [32064] * n                                                    |<sup>In(+)          ||
|**32080**|<sup>**Inverter_Active_Power**               |W   |                                                                           |In(-)<br>Out(+)||
|37765    |<sup>Battery_Charge_Discharge_Power          |W   |                                                                           |In(+)<br>Out(-)||
|         |<sup>Battery_Charge_Discharge_Power_with_Loss|W   |<sup>= [32064] * n - [32080]                                                    |In(+)<br>Out(-)||
|**37113**|<sup>**Power_Meter_Active_Power**            |W   |                                                                           |In(-)<br>Out(+)||
|         |<sup>House_Consumption_Power                 |W   |<sup>= [32064] - **(** [32064] - [32080] **)** - [37113]<br>= [32080] - [37113] |In(+)          ||
|         |                                        |    |                                                                           |               ||
|         |<sup>Solar_Yield_not_Corrected               |kWh |<sup>= Riemann_Integration( [32064] )                                           |               ||
|         |<sup>Solar_Yield                             |kWh |<sup>= Riemann_Integration( [32064] * n )                                       |               ||
|         |<sup>~FusionSolar_Yield_Total~               |kWh |<sup>= [32106] + [37066] - [37068]                                              |               ||
|         |<sup>~FusionSolar_Yield_Daily~               |kWh |<sup>= [32114] + [37015] - [37017]                                              |               ||
|**32106**|<sup>**Inverter_Total_Yield**                |kWh |                                                                           |               ||
|32114    |<sup>Inverter_Daily_Yield                    |kWh |                                                                           |               ||
|**37119**|<sup>**Power_Meter_Exported**                |kWh |                                                                           |               ||
|**37121**|<sup>**Power_Meter_Consumption**             |kWh |                                                                           |               ||
|37066    |<sup>Battery_Total_Charge                    |kWh |                                                                           |               ||
|37068    |<sup>Battery_Total_Discharge                 |kWh |                                                                           |               ||
|37015    |<sup>Battery_Day_Charge                      |kWh |                                                                           |               ||
|         |<sup>Battery_Day_Charge_with_Loss            |kWh |<sup>= [37015] + bat_in_loss                                                    |               ||
|37017    |<sup>Battery_Day_Discharge                   |kWh |                                                                           |               ||
|         |<sup>Battery_Day_Discharge_with_Loss         |kWh |<sup>= [37017] - bat_out_loss                                                   |               ||
|         |<sup>Inverter_Loss_Daily                     |kWh |<sup>= bat_in_loss + bat_out_loss<br>= Solar_Yield + [37017] - [37015] - [32114]|               ||
|         |<sup>House_Consumption_Energy_Total          |kWh |<sup>= [32106] + [37121] - [37119]                                              |               ||
|         |<sup>Solar_Yield_Self_Use_Total              |kWh |<sup>= [32106] - [37119]                                                        |               ||
|         |                                        |    |                                                                           |               ||
|37004    |<sup>Battery_State_of_Capacity               |%   |                                                                           |               ||
|         |<sup>Solar_Yield_Self_Sufficiency_Total      |%   |<sup>=&#160;Solar_Yield_Self_Use_Total&#160;/&#160;House_Consumption_Energy_Total<br>= ( [32106] - [37119] ) / ( [32106] + [37121] - [37119] )                                                                           |               ||
