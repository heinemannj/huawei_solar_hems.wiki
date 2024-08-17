# Welcome to the "Huawei Solar HEMS" Wiki!

Please note that the provided custom template sensors are based on a setup with one inverter and two batteries. This is reflected throughout the [README](https://github.com/heinemannj/huawei_solar_hems/blob/main/README.md) and these Wiki Pages.

# Flows, Definitions and Calculations

The diagram and the table below shows the definitions and calculations used for the power- and energy flows between the Solar PV, House, Batteries, and Grid.
These definitions are used in the naming convention of the custom template sensors included in the "Huawei Solar HEMS packages".

| Dashboard: Level 6                                                                              |
|:-----------------------------------------------------------------------------------------------:|
| ![Dashboard-6](https://github.com/heinemannj/huawei_solar_ems/blob/main/assets/dashboard-6.png) |

| Address | Sensor                                   | Unit | Calculation                                                             | Comment         |
|:-------:|:----------------------------------------:|:----:|:-----------------------------------------------------------------------:|:---------------:|
| 37004   | Battery_State_of_Capacity                | %    |                                                                         |                 |
|         |                                          |      |                                                                         |                 |
| 37765   | Battery_Charge_Discharge_Power           | W    |                                                                         | In (+), Out (-) |
|         | Battery_Charge_Discharge_Power_with_Loss | W    | [32064] - [32080]                                                       | In (+), Out (-) |
|         |                                          |      |                                                                         |                 |
| 37066   | Battery_Total_Charge                     | kWh  |                                                                         |                 |
| 37068   | Battery_Total_Discharge                  | kWh  |                                                                         |                 |
| 37015   | Battery_Day_Charge                       | kWh  |                                                                         |                 |
| 37017   | Battery_Day_Discharge                    | kWh  |                                                                         |                 |
|         | Inverter_Loss_Daily                      | kWh  | bat_in_loss + bat_out_loss<br>Solar_Yield + [37017] - [37015] - [32114] |                 |
