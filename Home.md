# Welcome to the "Huawei Solar HEMS" Wiki!

Please note that the provided custom template sensors are based on a setup with one inverter and two batteries. This is reflected throughout the [README](https://github.com/heinemannj/huawei_solar_hems/blob/main/README.md) and these Wiki Pages.

# Flows, Definitions and Calculations

The diagram and the table below shows the definitions and calculations used for the power- and energy flows between the Solar PV, House, Batteries, and Grid.
These definitions are used in the naming convention of the custom template sensors included in the "Huawei Solar HEMS packages".

| Dashboard: Level 6                                                                              |
| ----------------------------------------------------------------------------------------------- |
| ![Dashboard-6](https://github.com/heinemannj/huawei_solar_ems/blob/main/assets/dashboard-6.png) |

|Address|Sensor                                  |Unit|Calculation                                                                |Note             |
| -----:| -------------------------------------- | --:| ------------------------------------------------------------------------- | --------------- |
|37004  |Battery_State_of_Capacity               |%   |                                                                           |                 |
|       |                                        |    |                                                                           |                 |
|32064  |Inverter_Input_Power                    |W   |                                                                           |In (+)           |
|       |Inverter_Input_Power_Corrected          |W   |= [32064] * n                                                              |In (+)           |
|32080  |Inverter_Active_Power                   |W   |                                                                           |In (-)<br>Out (+)|
|37765  |Battery_Charge_Discharge_Power          |W   |                                                                           |In (+)<br>Out (-)|
|       |Battery_Charge_Discharge_Power_with_Loss|W   |= [32064] - [32080]                                                        |In (+)<br>Out (-)|
|37113  |Power_Meter_Active_Power                |W   |                                                                           |In (-)<br>Out (+)|
|       |House_Consumption_Power                 |W   |= [32064] - **(** [32064] - [32080] **)** - [37113]<br>= [32080] - [37113] |In (+)           |
|       |                                        |    |                                                                           |                 |
|       |Solar_Yield_not_Corrected               |kWh |= Riemann_Integration( [32064] )                                           |                 |
|       |Solar_Yield                             |kWh |= Riemann_Integration( [32064] * n )                                       |                 |
|37066  |Battery_Total_Charge                    |kWh |                                                                           |                 |
|37068  |Battery_Total_Discharge                 |kWh |                                                                           |                 |
|37015  |Battery_Day_Charge                      |kWh |                                                                           |                 |
|       |Battery_Day_Charge_with_Loss            |kWh |= [37015] + bat_in_loss                                                    |                 |
|37017  |Battery_Day_Discharge                   |kWh |                                                                           |                 |
|       |Battery_Day_Discharge_with_Loss         |kWh |= [37017] - bat_out_loss                                                   |                 |
|       |Inverter_Loss_Daily                     |kWh |= bat_in_loss + bat_out_loss<br>= Solar_Yield + [37017] - [37015] - [32114]|                 |

