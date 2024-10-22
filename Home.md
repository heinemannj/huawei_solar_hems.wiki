# Welcome to the "Huawei Solar HEMS" Wiki!

For installation follow all [prerequisites and installation guides](Installation) strictly!

* **Step by step**.

Notes:

The provided custom template sensors are based on a **Huawei Solar setup with one inverter and two batteries**. This is reflected throughout the [README](https://github.com/heinemannj/huawei_solar_hems/blob/main/README.md) and these Wiki Pages.

# Table of Contents

- [Home](Home)
  - [Welcome](#welcome-to-the-huawei-solar-hems-wiki)
  - [Table of Contents](#table-of-contents)
  - [Overview of used Sensors](#overview-of-used-sensors)
  - [Flows, Definitions and Calculations](#flows-definitions-and-calculations)
  - [Supporting staff](#supporting-staff)
    - [PVGIS](PVGIS)
- [Installation](Installation)
  - [General](Installation)
  - [Prerequisites](Installation#prerequisites)
    - [Environment](Environment)
      - [Network](Environment#network)
        - [DHCP and DNS](Environment#dhcp-and-dns)
        - [LAN](Environment#lan)
        - [WiFi 5 / WiFi 6 / WiFi 7](Environment#wifi-5--wifi-6--wifi-7)
        - [Topology - IPv6 mDNS](Environment#topology---ipv6-mdns)
      - [Mini PC server](Environment#mini-pc-server)
        - [Bare metal](Environment#bare-metal)
        - [PROXMOX VE powerhouse](Environment#proxmox-ve-powerhouse)
      - [Home Assistant OS](Environment#home-assistant-os)
    - [Advanced configuration](Installation#advanced-configuration)
      - [Access to files](https://www.home-assistant.io/common-tasks/os/#configuring-access-to-files)
      - [Editing configuration.yaml](https://www.home-assistant.io/docs/configuration/#editing-configurationyaml)
      - [Validating the configuration](https://www.home-assistant.io/docs/configuration/#validating-the-configuration)
      - [Reloading the configuration to apply changes](https://www.home-assistant.io/docs/configuration/#reloading-the-configuration-to-apply-changes)
      - [Troubleshooting the configuration](https://www.home-assistant.io/docs/configuration/#troubleshooting-the-configuration)
    - [HACS](Installation#hacs)
    - [Add-ons](Installation#add-ons)
      - [Energy Management for Home Assistant (EMHASS)](EMHASS-Add‐on)
        - [Introduction](EMHASS-Add‐on#introduction)
        - [Forecast data](EMHASS-Add‐on#forecast-data)
        - [Optimization plan](EMHASS-Add‐on#optimization-plan)
          - [Check points](EMHASS-Add‐on#check-points)
          - [Dependencies](EMHASS-Add‐on#dependencies)
          - [Setup](EMHASS-Add‐on#setup)
          - [Automation](EMHASS-Add‐on#automation)
          - [Logs](EMHASS-Add‐on#logs)
        - [Configuration parameters](EMHASS-Add‐on#configuration-parameters)
          - [Home Assistant (HA) integration](EMHASS-Add‐on#home-assistant-ha-integration)
          - [Deferrable Load](EMHASS-Add‐on#deferrable-load)
          - [Electricity spot price forecast](EMHASS-Add‐on#electricity-spot-price-forecast)
          - [PV power production forecast](EMHASS-Add‐on#pv-power-production-forecast)
          - [Huawei Smart Energy Controller](EMHASS-Add‐on#huawei-smart-energy-controller)
          - [Huawei Smart String ESS](EMHASS-Add‐on#huawei-smart-string-ess)
    - [Integrations](Installation#integrations)
      - [Huawei Solar](Huawei-Solar-Integration)
        - [Prerequisites](Huawei-Solar-Integration#prerequisites)
        - [Installation](Huawei-Solar-Integration#installation)
        - [Services](Huawei-Solar-Integration#services)
        - [Inverter polling frequency](Huawei-Solar-Integration#inverter-polling-frequency)
        - [Sensors](Huawei-Solar-Integration#sensors)
      - [Solcast](Solcast-Integration)
        - [Prerequisites](Solcast-Integration#prerequisites)
        - [Installation](Solcast-Integration#installation)
      - [EPEXSpot](EPEXSpot-Integration)
        - [Prerequisites](EPEXSpot-Integration#prerequisites)
        - [Installation](EPEXSpot-Integration#installation)
      - [Sun2](Sun2-Integration)
        - [Prerequisites](Sun2-Integration#prerequisites)
        - [Installation](Sun2-Integration#installation)
      - Multiscrape
      - [Electricity Maps](Electricity-Maps-Integration)
        - [Prerequisites](Electricity-Maps-Integration#prerequisites)
        - [Installation](Electricity-Maps-Integration#installation)
      - RESTful
      - [Season](Season-Integration)
        - [Prerequisites](Season-Integration#prerequisites)
        - [Installation](Season-Integration#installation)
    - [Lovelace Cards](Installation#lovelace-cards)
    - [Huawei Solar HEMS](Installation#huawei-solar-hems)
      - [Custom Sensors](Installation#custom-sensors)
      - [Automations](Installation#automations)
      - [Dashboards](Installation#dashboards)

# Overview of used Sensors

![image](https://github.com/wlcrs/huawei_solar/assets/3251642/227ac480-57c8-4ce5-8438-0b672f43bffa)

# Flows, Definitions and Calculations

The diagram and the table below shows the definitions and calculations used for the power- and energy flows between the Solar PV, House, Batteries, and Grid. These definitions are used in the naming convention of the custom template sensors included in the "Huawei Solar HEMS packages".

| Dashboard: Level 6|
| -----------------------------------------------------------------------------------------------|
| ![Dashboard-6](https://github.com/heinemannj/huawei_solar_ems/blob/main/assets/dashboard-6.png)|

|<sub>Reg|<sub>Sensor|<sub>Unit|<sub>Calculation|
| ------:| --------- | -------:| -------------- |
|<sub>**32016**|<sub>Inverter_PV_1_Voltage|<sub>V||
|<sub>**32017**|<sub>Inverter_PV_1_Current|<sub>A||
||<sub>Inverter_PV_1_Power|<sub>W|<sub>= **[32016] * [32017]**|
|<sub>**32018**|<sub>Inverter_PV_2_Voltage|<sub>V||
|<sub>**32019**|<sub>Inverter_PV_2_Current|<sub>A||
||<sub>Inverter_PV_2_Power|<sub>W|<sub>= **[32018] * [32019]**|
||<sub>Inverter_PV_Power<br>**pv_power**|<sub>W|<sub>= pv_1_power * pv_2_power<br>= **[32016] * [32017]** + **[32018] * [32019]**|
|<sub>**32064**|<sub>**Inverter_Input_Power**<br>inv_in_power|<sub>W||
||<sub>~Inverter_Input_Power_Corrected<sup> 1~|<sub>W|~<sub>= [32064]*n~|
|<sub>**32080**|<sub>**Inverter_Active_Power**<br>inv_active_power|<sub>W|<sub>In(-), Out(+)|
|<sub>37765|<sub>~Batteries_Charge_Discharge_Power~|<sub>W|<sub>= bat_active_power<br>= inv_in_power - inv_active_power<br>In(+), Out(-)|
||<sub>**Batteries_Active_Power**<br>bat_active_power|<sub>W|<sub>= inv_in_power - inv_active_power<br>**= [32064] - [32080]**<br>In(+), Out(-)|
||<sub>Batteries_Charge_Power|<sub>W|<sub>= max(0, **[32064] - [32080]**)|
||<sub>Batteries_Charge_Power_Average_last_30mins|<sub>W|<sub>= statistics(max(0, **[32064] - [32080]**, mean, 0.5h)|
||<sub>Batteries_Charge_from_Grid_Power<br>inv_in_grid_power|<sub>W|<sub>= -min(0, inv_active_power)<br>= -min(0, **[32080]**)|
||<sub>Batteries_Discharge_Power|<sub>W|<sub>= -min(0, **[32064] - [32080]**)|
||<sub>Batteries_Discharge_Power_Average_last_24h|<sub>W|<sub>= statistics(-min(0, **[32064] - [32080]**), mean, 24h)|
|<sub>**37113**|<sub>**Power_Meter_Active_Power**<br>pm_active_power|<sub>W|<sub>In(-), Out(+)|
||<sub>Grid_Import_Power|<sub>W|<sub>= -min(0, **[37113]**)|
||<sub>Grid_Export_Power|<sub>W|<sub>= max(0, **[37113]**)|
||<sub>**House_Consumption_Power**|<sub>W|<sub>= inv_in_power - bat_active_power - pm_active_power<br>= inv_in_power - (inv_in_power - inv_active_power) - pm_active_power<br>= inv_active_power - pm_active_power<br>= **[32080] - [37113]**|
|||||
|<sub>**32108**|<sub>Inverter_Total_DC_Input_Energy<br>**PV_Yield**|<sub>kWh|<sub>= pv_yield_strings|
||<sub>PV_Yield_Quarter_Hourly<br>PV_Yield_Hourly<br>PV_Yield_Daily|<sub>kWh|<sub>= UM(pv_yield)<br>= UM(**[32108]**)|
||<sub>**PV_Yield_Strings**|<sub>kWh|<sub>= integration(pv_power, left)<br>= integration(**[32016] * [32017] + [32018] * [32019]**, left)|
||<sub>PV_Yield_Strings_Quarter_Hourly<br>PV_Yield_Strings_Hourly<br>PV_Yield_Strings_Daily|<sub>kWh|<sub>= UM(**pv_yield_strings**)|
||<sub>**Solar_Yield <sup>3**<br>inv_in_solar|<sub>kWh|<sub>= integration(inv_in_power, left)<br>= integration(**[32064]**, left)|
||<sub>Solar_Yield_Quarter_Hourly<br>Solar_Yield_Hourly<br>Solar_Yield_Daily|<sub>kWh|<sub>= UM(**[**<sup>3 </sup>**solar_yield]**)|
||<sub>~FusionSolar_Yield_Total~|<sub>kWh|<sub>= inv_out + Batteries_Total_Charge - Batteries_Total_Discharge<br>= [32106] + [37066] - [37068]|
||<sub>~FusionSolar_Yield_Daily~|<sub>kWh|<sub>= [32114] + [37015] - [37017]|
|<sub>**32106**|<sub>**Inverter_Total_Yield**<br>inv_out|<sub>kWh||
||<sub>Inverter_Yield_Quarter_Hourly<br>Inverter_Yield_Hourly<br>Inverter_Yield_Weekly<br>Inverter_Yield_Monthly<br>Inverter_Yield_Yearly|<sub>kWh|<sub>= UM(**[32106]**)|
|<sub>**32114**|<sub>**Inverter_Daily_Yield**|<sub>kWh||
|<sub>**37119**|<sub>**Power_Meter_Exported**<br>grid_out|<sub>kWh||
||<sub>Power_Meter_Exported_Energy_Daily<br>Power_Meter_Exported_Energy_Weekly<br>Power_Meter_Exported_Energy_Monthly<br>Power_Meter_Exported_Energy_Yearly|<sub>kWh|<sub>= UM(**[37119]**)||
|<sub>**37121**|<sub>**Power_Meter_Consumption**<br>grid_in|<sub>kWh||
||<sub>Power_Meter_Consumption_Energy_Hourly<br>Power_Meter_Consumption_Energy_Daily<br>Power_Meter_Consumption_Energy_Weekly<br>Power_Meter_Consumption_Energy_Monthly<br>Power_Meter_Consumption_Energy_Yearly|<sub>kWh|<sub>= UM(**[37121]**)|
|<sub>37066|<sub>Batteries_Total_Charge|<sub>kWh|||
||<sub>Batteries_Charge_from_Grid_Energy_Total<br>inv_in_grid|<sub>kWh|<sub>=&#160;integration(inv_in_grid_power, left)|
||<sub>Batteries_Charge_from_Grid_Energy_Daily|<sub>kWh|<sub>= UM(inv_in_grid)|
|<sub>37068|<sub>Batteries_Total_Discharge|<sub>kWh||
|<sub>37015|<sub>Batteries_Day_Charge|<sub>kWh||
||<sub>Batteries_Day_Charge_with_Loss<br>bat_in|<sub>kWh|<sub>= [37015] + <sup>5 </sup>bat_in_loss|
|<sub>37017|<sub>Batteries_Day_Discharge|<sub>kWh||
||<sub>Batteries_Day_Discharge_with_Loss<br>bat_out|<sub>kWh|<sub>= [37017] - <sup>6 </sup>bat_out_loss|
||<sub>Inverter_Loss_Daily <sup>4|<sub>kWh|<sub>= <sup>5 </sup>bat_in_loss + <sup>6 </sup>bat_out_loss<br>= Solar_Yield_Daily + [37017] - [37015] - [32114]|
||<sub>Batteries_Charge_Loss_Daily <sup>5</sup><br>bat_in_loss|<sub>kWh|<sub>if([37765] >= 0)<br>= <sup>4 </sup>inverter_loss - <sup>6 </sup>bat_out_loss|
||<sub>Batteries_Discharge_Loss_Daily <sup>6</sup><br>bat_out_loss|<sub>kWh|<sub>if([37765] < 0)<br>= <sup>4 </sup>inverter_loss - <sup>5 </sup>bat_in_loss|
||<sub>**House_Consumption_Energy_Total**<br>house_in|<sub>kWh|<sub>= inv_out + grid_in - gid_out - inv_in_grid<br>= **[32106] + [37121] - [37119]** - inv_in_grid|
||<sub>House_Consumption_Energy_Weekly<br>House_Consumption_Energy_Monthly<br>House_Consumption_Energy_yearly|<sub>kWh|<sub>= UM(house_in)|
||<sub>**House_Consumption_Energy_Daily**|<sub>kWh|<sub>= **[32114]** + UM(**[37121]**) - UM(**[37119]** - UM(inv_in_grid) )|
||<sub>House_Consumption_Solar_Energy_Daily<br>house_consumption_solar|<sub>kWh|<sub>= inv_in_solar + inv_in_grid - bat_in - grid_out|
||<sub>Solar_Yield_Self_Use_Total<br>Inverter_Yield_Self_Use_Total|<sub>kWh|<sub>= inv_out - gid_out - inv_in_grid<br>= **[32106]** - **[37119]** - inv_in_grid|
||<sub>Inverter_Yield_Self_Use_Daily|<sub>kWh|<sub>= **[32114]** - UM(**[37119]**) - UM(inv_in_grid)|
|||||
|<sub>**37046**|<sub>Batteries Maximum charge power<br>bat_rated_discharge_power|<sub>W||
|<sub>**37048**|<sub>Batteries Maximum discharge power<br>bat_rated_discharge_power|<sub>W||
|<sub>**37760**|<sub>Batteries State of capacity<br>bat_soc|<sub>%||
|<sub>**37758**|<sub>Batteries_Rated_Capacity|<sub>Wh||
||<sub>Batteries_Rated_Charge_Energy|<sub>kWh|<sub>= **[37758]** * 1.15|
||<sub>Batteries_State_of_Capacity_Energy<br>bat_soc_energy|<sub>kWh|<sub>= **[37758]** * 1.15 * **[37760]** / 100|
||<sub>Batteries_State_of_Capacity_remaining_Charge_Energy|<sub>kWh|<sub>= **[37758]** * 1.15 * (1 - **[37760]** / 100)|
||<sub>Batteries_State_of_Capacity_remaining_Charge_Time|<sub>h|<sub>= bat_soc_energy_remaining / bat_charge_power_average_last_30mins / 1000|
||<sub>Batteries_State_of_Capacity_remaining_Discharge_Time|<sub>h|<sub>= bat_soc_energy / bat_discharge_power_average_last_24h / 1000|
||<sub>Solar_Yield_Self_Sufficiency_Total<br>House_Self_Sufficiency_Total|<sub>%|<sub>=&#160;self_use&#160;/&#160;house_in<br>= ( inv_out - gid_out - inv_in_grid ) / ( inv_out + grid_in - gid_out - inv_in_grid )<br>=&#160;(&#160;**[32106]**&#160;-&#160;**[37119]**&#160; - inv_in_grid )&#160;/&#160;(&#160;**[32106]**&#160;+&#160;**[37121]**&#160;-&#160;**[37119]** - inv_in_grid&#160;)|
||<sub>House_Self_Sufficiency_Daily|<sub>%|<sub>= ( **[32114]** - UM(**[37119]**) - inv_in_grid ) / ( **[32114]** + UM(**[37121]**) - UM(**[37119]**) - UM(inv_in_grid) )|
|<sub>32087|<sub>Inverter_Internal_Temperature|<sub>°C||
|<sub>30362|<sub>Inverter_Rated_power<br>inv_rated_power|<sub>W|
|<sub>30075|<sub>Inverter Max active power<br>inv_max_active_power|<sub>W|
||<sub>Inverter_Efficiency_Daily|<sub>%||
||<sub>Inverter_Efficiency_Average|<sub>%||

|<sub>Variable|<sub>Entity|<sub>Type|<sub>Unit|<sub>Platform|
| --- | --- | --- | ---:| --- |
|<sub>bat_soc_setpoint_low|<sub>input_number.batteries_soc_setpoint_low|||
|<sub>bat_soc_setpoint_neutral|<sub>input_number.batteries_soc_setpoint_neutral|||
|<sub>bat_soc_setpoint_high|<sub>input_number.batteries_soc_setpoint_high|||
|<sub>bat_soc_setpoint_forcible_charge|<sub>input_number.batteries_soc_setpoint_forcible_charge|||
|||||
|<sub>epexspot_quantile_setpoint_low|<sub>input_number.epexspot_quantile_setpoint_low|||
|<sub>epexspot_quantile_setpoint_neutral|<sub>input_number.epexspot_quantile_setpoint_neutral|||
|<sub>epexspot_quantile_setpoint_high|<sub>input_number.epexspot_quantile_setpoint_high|||
|||||
|<sub>pv_1_current|<sub>sensor.inverter_pv_1_current|||
|<sub>pv_1_voltage|<sub>sensor.inverter_pv_1_voltage|||
|<sub>pv_2_current|<sub>sensor.inverter_pv_2_current|||
|<sub>pv_2_voltage|<sub>sensor.inverter_pv_2_voltage|||
|||||
|<sub>inv_rated_power|<sub>sensor.inverter_rated_power|||
|<sub>inv_max_active_power|<sub>sensor.inverter_power|||
|||||
|<sub>inv_input_power|<sub>sensor.inverter_input_power|||
|<sub>inv_active_power|<sub>sensor.inverter_active_power|||
|<sub>grid_active_power|<sub>sensor.power_meter_active_power|||
|<sub>house_power|<sub>sensor.house_consumption_power|||
|||||
|<sub>bat_rated_capacity|<sub>sensor.batteries_rated_capacity|||
|<sub>bat_rated_charge_power|<sub>sensor.batteries_maximum_charge_power|||
|<sub>bat_rated_discharge_power|<sub>sensor.batteries_maximum_discharge_power|||
|||||
|<sub>bat_power|<sub>sensor.batteries_charge_discharge_power|||
|<sub>bat_charge_power_average_last_30mins|<sub>sensor.batteries_charge_power_average_last_30mins|||
|<sub>bat_discharge_power_average_last_24h|<sub>sensor.batteries_discharge_power_average_last_24h|||
|||||
|<sub>bat_soc|<sub>sensor.batteries_state_of_capacity|||
|||||
|<sub>pv_yield_total|<sub>sensor.inverter_total_dc_input_energy|||
|<sub>inv_out_total|<sub>sensor.inverter_total_yield|||
|<sub>bat_in_total|<sub>sensor.batteries_total_charge|||
|<sub>bat_out_total|<sub>sensor.batteries_total_discharge|||
|<sub>grid_out_total|<sub>sensor.power_meter_exported|||
|<sub>grid_in_total|<sub>sensor.power_meter_consumption|||
|||||
|<sub>pv_yield|<sub>sensor.pv_yield_daily|||
|<sub>solar_yield|<sub>sensor.solar_yield_daily|||
|||||
|<sub>inv_in_solar|<sub>sensor.solar_yield_daily|||
|<sub>inv_in_grid|<sub>sensor.batteries_charge_from_grid_energy_daily|||
|<sub>inv_out|<sub>sensor.inverter_daily_yield|||
|<sub>inv_loss|<sub>sensor.inverter_loss_daily|||
|<sub>bat_in|<sub>sensor.batteries_day_charge|||
|<sub>bat_in_with_loss|<sub>sensor.batteries_day_charge_with_loss|||
|<sub>bat_in_loss|<sub>sensor.batteries_charge_loss_daily|||
|<sub>bat_out|<sub>sensor.batteries_day_discharge|||
|<sub>bat_out_with_loss|<sub>sensor.batteries_day_discharge_with_loss|||
|<sub>bat_out_loss|<sub>sensor.batteries_discharge_loss_daily|||
|<sub>grid_out|<sub>sensor.power_meter_exported_energy_daily|||
|<sub>grid_in|<sub>sensor.power_meter_consumption_energy_daily|||
|||||
|<sub>grid_power_forecast|<sub>sensor.p_grid_forecast|||
|<sub>load_power_forecast|<sub>sensor.p_load_forecast|||
|<sub>inv_active_power_forecast|<sub>sensor.p_hybrid_inverter|||
|<sub>prediction_status|<sub>sensor.optim_status|||
|||||
|<sub>load_energy_forecast|<sub>sensor.load_forecast_remaining_today_every_minute|||
|<sub>solar_energy_forecast|<sub>sensor.solcast_forecast_remaining_today_every_minute|||
|<sub>bat_charge_energy_remaining|<sub>sensor.batteries_state_of_capacity_remaining_charge_energy|||
|||||
|<sub>inv_out_weekly|<sub>sensor.inverter_yield_weekly|||
|<sub>inv_out_monthly|<sub>sensor.inverter_yield_monthly|||
|<sub>inv_out_yearly|<sub>sensor.inverter_yield_yearly|||
|||||
|<sub>grid_out_weekly|<sub>sensor.power_meter_exported_energy_weekly|||
|<sub>grid_out_monthly|<sub>sensor.power_meter_exported_energy_monthly|||
|<sub>grid_out_yearly|<sub>sensor.power_meter_exported_energy_yearly|||
|||||
|<sub>self_sufficiency_total|<sub>sensor.house_self_sufficiency_total|||
|<sub>self_sufficiency_daily|<sub>sensor.house_self_sufficiency_daily|||
|||||
|<sub>sun_rising_time|<sub>sensor.hems_sun_rising|||
|<sub>sun_setting_time|<sub>sensor.hems_sun_setting|||
|<sub>solar_noon_time|<sub>sensor.hems_sun_solar_noon|||
|<sub>prediction_end_time|<sub>sensor.hems_sun_prediction_end|||
|<sub>pv_excess_start_time|<sub>sensor.hems_sun_pv_excess_start|||
|<sub>pv_excess_end_time|<sub>sensor.hems_sun_pv_excess_end|||
|||||
|<sub>epexspot_price|<sub>sensor.epex_spot_data_price|||
|<sub>epexspot_price_1|<sub>sensor.epex_spot_data_price_3|||
|<sub>epexspot_price_2|<sub>sensor.epex_spot_data_price_1|||
|<sub>epexspot_price_3|<sub>sensor.epex_spot_data_price_2|||
|||||
|<sub>epexspot_net_price|<sub>sensor.epex_spot_data_net_price|||
|<sub>epexspot_net_price_1|<sub>sensor.epex_spot_data_net_price_3|||
|<sub>epexspot_net_price_2|<sub>sensor.epex_spot_data_net_price_1|||
|<sub>epexspot_net_price_3|<sub>sensor.epex_spot_data_net_price_2|||
|||||
|<sub>epexspot_quantile|<sub>sensor.epex_spot_data_quantile|||
|<sub>epexspot_quantile_1|<sub>sensor.epex_spot_data_quantile_3|||
|<sub>epexspot_quantile_2|<sub>sensor.epex_spot_data_quantile_1|||
|<sub>epexspot_quantile_3|<sub>sensor.epex_spot_data_quantile_2|||
|||||
|<sub>epexspot_data_update|<sub>binary_sensor.epex_spot_data_update|||
|||||
|<sub>solcast_forecast_today|<sub>sensor.solcast_pv_forecast_prognose_heute|||
|<sub>solcast_forecast_tomorrow|<sub>sensor.solcast_pv_forecast_prognose_fur_morgen|||
|||||
|<sub>solcast_last_poll_time|<sub>sensor.solcast_pv_forecast_zuletzt_abgefragte_api|||
|<sub>solcast_api_request_limit|<sub>sensor.solcast_pv_forecast_api_limit|||
|<sub>solcast_api_request_used|<sub>sensor.solcast_pv_forecast_verwendete_api|||
|||||
|<sub>sg_ready_hp_lock|<sub>switch.406_wp_sg_ready_evu|||
|<sub>sg_ready_pv_excess|<sub>switch.406_wp_sg_ready_pv_ma|||

#
# - automation.emhass_naive_mpc_optim_forecast
#
# - binary_sensor.batteries_charge_from_grid
# - binary_sensor.batteries_maximum_charging_power
# - binary_sensor.batteries_maximum_discharging_power
# - binary_sensor.batteries_forcible_charge
#
# - sensor.emhass_prediction_horizon
# - sensor.load_forecast_remaining_today_every_minute
# - sensor.solcast_forecast_remaining_today_every_minute
#
# - sensor.emhass_forecast_data
#
# - input_number.batteries_soc_setpoint_low
# - input_number.batteries_soc_setpoint_neutral
# - input_number.batteries_soc_setpoint_high
# - input_number.batteries_soc_setpoint_forcible_charge
#
# - input_number.epexspot_quantile_setpoint_low
# - input_number.epexspot_quantile_setpoint_neutral
# - input_number.epexspot_quantile_setpoint_high
#
# ########## Rest commands ##########
# 
# - emhass_publish_data
# - emhass_perfect_optim
# - emhass_dayahead_optim_forecast
# - emhass_naive_mpc_optim_forecast
#
# - emhass_ml_load_forecast_model_fit
# - emhass_ml_load_forecast_model_predict
# - emhass_ml_load_forecast_model_tune

# - automation.epex_spot_fetch_data
#
# - binary_sensor.epex_spot_data_update
#
# - sensor.hwc_charge_interval_night
# - sensor.heating_off_interval_morning
# - sensor.heating_off_interval_evening
#
# - sensor.epex_spot_data_price
# - sensor.epex_spot_data_net_price
# - sensor.epex_spot_data_quantile

#
# - sensor.sg_ready_mode
#

#
# - sensor.batteries_discharge_power_average_last_24h
# - sensor.batteries_charge_power_average_last_30mins
#
# - sensor.batteries_state_of_capacity_energy
# - sensor.batteries_state_of_capacity_remaining_discharge_time
# - sensor.batteries_state_of_capacity_remaining_charge_energy
# - sensor.batteries_state_of_capacity_remaining_charge_time
#

#
# - sensor.inverter_loss_daily
# - sensor.batteries_day_discharge_with_loss
# - sensor.batteries_day_charge_with_loss
# - sensor.batteries_discharge_loss_daily
# - sensor.batteries_charge_loss_daily
#

#
# - sensor.inverter_pv_1_power
# - sensor.inverter_pv_2_power
# - sensor.inverter_pv_power
#
# - sensor.inverter_total_solar_yield
# - sensor.inverter_total_efficiency
#
# - sensor.inverter_daily_solar_yield
# - sensor.inverter_daily_efficiency
#
# - sensor.pv_yield_strings
#
# - sensor.pv_yield_strings_quarter_hourly
# - sensor.pv_yield_strings_hourly
# - sensor.pv_yield_strings_daily
#
# - sensor.pv_yield_quarter_hourly
# - sensor.pv_yield_hourly
#
# - sensor.solar_yield_quarter_hourly
# - sensor.solar_yield_hourly
#
# - sensor.inverter_yield_quarter_hourly
# - sensor.inverter_yield_hourly
#

#
# - sensor.house_consumption_energy_total
# - sensor.inverter_yield_self_use_total
# - sensor.house_self_sufficiency_total
#
# - sensor.house_consumption_energy_daily
# - sensor.house_consumption_solar_energy_daily
# - sensor.inverter_yield_self_use_daily
# - sensor.house_self_sufficiency_daily
# - sensor.house_consumption_energy_daily_control
#
# - sensor.inverter_yield_self_use_weekly
# - sensor.inverter_yield_self_use_monthly
# - sensor.inverter_yield_self_use_yearly
#
# - sensor.power_meter_consumption_energy_hourly
# - sensor.power_meter_consumption_energy_daily
# - sensor.power_meter_consumption_energy_weekly
# - sensor.power_meter_consumption_energy_monthly
# - sensor.power_meter_consumption_energy_yearly
#
# - sensor.power_meter_exported_energy_daily
# - sensor.power_meter_exported_energy_weekly
# - sensor.power_meter_exported_energy_monthly
# - sensor.power_meter_exported_energy_yearly
#
# - sensor.inverter_yield_weekly
# - sensor.inverter_yield_monthly
# - sensor.inverter_yield_yearly
#
# - sensor.house_consumption_energy_weekly
# - sensor.house_consumption_energy_monthly
# - sensor.house_consumption_energy_yearly
#

#
# - sensor.house_consumption_power
# - sensor.batteries_active_power
# - sensor.batteries_charge_power
# - sensor.batteries_discharge_power
# - sensor.batteries_charge_from_grid_power
# - sensor.grid_export_power
# - sensor.grid_import_power
#

#
# - sensor.inverter_input_power_corrected
# - sensor.solar_yield
# - sensor.solar_yield_daily
#
# - sensor.pv_yield_daily
#
# - sensor.batteries_charge_from_grid_energy_total
# - sensor.batteries_charge_from_grid_energy_daily
#

#
# - automation.solcast_pv_forecast_api_update
#
# - sensor.solcast_pv_forecast_api_update
#

#
# - sensor.hems_sun_prediction_end
# - sensor.hems_sun_pv_excess_end
# - sensor.hems_sun_pv_excess_start
#

#
# ########## Rest Sensors ##########
#
# - sensor.tibber_prices
# - sensor.tibber_electricity_spot_price
# - sensor.tibber_hourly_cost
# - sensor.tibber_daily_cost
# - sensor.tibber_monthly_cost
# - sensor.tibber_yearly_cost
#
# ########## Multiscrape Sensors ##########
#
# - sensor.tibber_strompreisentwicklung_website_text
#
# ########## Entities ##########
#
# - sensor.tibber_hourly_cost_total
# - sensor.tibber_daily_cost_total
# - sensor.tibber_monthly_cost_total
# - sensor.tibber_yearly_cost_total
#
# - sensor.tibber_hourly_cost_statistics
# - sensor.tibber_daily_cost_statistics
# - sensor.tibber_monthly_cost_statistics
# - sensor.tibber_yearly_cost_statistics
#
# - input_number.tibber_basic_fee_monthly
# - input_number.tibber_grid_usage_fee_daily
# - input_number.tibber_electricity_meter_fee_daily
# - input_number.tibber_vat_rate
#

# Supporting staff

* [PVGIS](PVGIS)