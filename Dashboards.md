# Level One

![image](https://user-images.githubusercontent.com/3251642/235351541-3fe96a4b-1b24-4a92-8f77-63b6b9632f5f.png)

|Dashboard|Row|Cards             |Integration        |Custom Sensors                       |Cards                              |
|---------|---|------------------|-------------------|-------------------------------------|-----------------------------------|
|Level One|[1](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/views/421-pv.yaml)|[Weather (Hourly)](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-hourly-weather-card.yaml)|Weather integration|TBD by your own                      |[custom:hourly-weather](#c6)       |
|Level One|[2](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/views/421-pv.yaml)|[Power Flows (Now)](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-power-flow-card.yaml)<br>[Solar Power](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-solar-power-gauge-card.yaml)<br>[Battery Capacity](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-battery-capacity-gauge-card.yaml)<br>[Battery Status](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-battery-status-card.yaml)<br>[Self Sufficiency](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-self-sufficiency-gauge-card.yaml)<br>[Inverter Temp.](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-inverter-temp-gauge-card.yaml)<br>[Misc. Status](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-misc-status-card.yaml)<br>[Energy Flows (Today)](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-energy-flow-card.yaml)|[Huawei Solar](#Huawei-Solar-integration-Sensors)|[Solar Yield](#S1)<br>[Battery Status](#S2)<br>[Battery Corrections](#S3)<br>[Power Flows](#S5)<br>[Energy Flows](#S6)|[custom:power-flow-card-plus](#c7)<br>[custom:energy-flow-card-plus](#c8)<br>[gauge](#c9)<br>[custom:vertical-stack-in-card](#c5)<br>[custom:mushroom-template-card](#c11)|
|Level One|[2](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/views/421-pv.yaml)|[Solar Forecast](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-solar-forecast-chart-large-width.yaml)|[Solcast Solar](https://github.com/oziee/ha-solcast-solar)|[Power Flows](#S5)<br>[Remaining Solar Forecast](#S7)|[custom:apexcharts-card](#c10)|
|Level One|[3](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/views/421-pv.yaml)|[Solar Yield - Self Use](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-solar-yield-self-use_radial_chart.yaml)<br>[Solar Yield - Self Sufficiency](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-solar-yield-self-sufficiency_radial_chart.yaml)<br>[Solar Yield - Usage (Today)](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-solar-yield-usage-today_donut_chart.yaml)<br>[House - Consumption (Today)](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-house-consumption-today_donut_chart.yaml)<br>[Inverter - Input/Output (Today)](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-inverter-input-output-today_donut_chart.yaml)<br>[Inverter - Loss (Today)](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/420-pv-inverter-loss-today_donut_chart.yaml)|[Huawei Solar](#Huawei-Solar-integration-Sensors)|[Solar Yield](#S1)<br>[Energy Flows](#S6)<br>[Battery Corrections](#S3)|[custom:apexcharts-card](#c10)|

# Level Two

![image](https://user-images.githubusercontent.com/3251642/235344073-e843e209-4062-40bc-9829-44807bbb017c.png)

|Dashboard  |Column               |Integration |Custom Sensors                       |Cards                    |Background Image|Image Size|
|-----------|---------------------|------------|-------------------------------------|-------------------------|----------------|----------|
|Level Two|[1](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/422-pv-col-1.yaml)|[Huawei Solar](#Huawei-Solar-integration-Sensors)|[All Custom Sensors](#Custom-Sensors)|[picture-elements](#c12)<br>[custom:bar-card](#c13)|[sun2000-luna2000.png](https://github.com/heinemannj/home-assistant-config/blob/master/www/images/huawei-solar/sun2000-luna2000.png)|`800 x 628 px`|
|Level Two|[2](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/422-pv-col-2.yaml)|[Huawei Solar](#Huawei-Solar-integration-Sensors)|[All Custom Sensors](#Custom-Sensors)|[custom:apexcharts-card](#c10)||

Upload [picture-elements](https://www.home-assistant.io/dashboards/picture-elements/) card background image to
[HA www image folder](https://www.home-assistant.io/integrations/http#hosting-files) `/config/www/images/huawei-solar` and ensure that the image size will not change.

![image](https://github.com/wlcrs/huawei_solar/assets/3251642/ada735bd-be95-4cb6-b3a7-2c0c14f2f49b)

# Level Three

![image](https://github.com/wlcrs/huawei_solar/assets/3251642/bcb981cb-a835-4781-9823-d4debc71357b)

|Dashboard |Column               |Integration |Custom Sensors                       |Cards                    |Background Image|Image Size|
|----------|---------------------|------------|-------------------------------------|-------------------------|----------------|----------|
|Level Three|[1](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/cards/423-pv-col-1.yaml)|[Huawei Solar](#Huawei-Solar-integration-Sensors)|[All Custom Sensors](#Custom-Sensors)|[picture-elements](#c12)|[sun2000-luna2000-power-energy-flows.png](https://github.com/heinemannj/home-assistant-config/blob/master/www/images/huawei-solar/sun2000-luna2000-power-energy-flows.png)|`953 x 508 px`|
|Level Three|[2](https://github.com/heinemannj/home-assistant-config/blob/master/dashboards/420-pv/views/423-pv.yaml)|[Huawei Solar](#Huawei-Solar-integration-Sensors)|[All Custom Sensors](#Custom-Sensors)|[custom:power-flow-card-plus](#c7)<br>[custom:energy-flow-card-plus](#c8)||

Upload [picture-elements](https://www.home-assistant.io/dashboards/picture-elements/) card background image to
[HA www image folder](https://www.home-assistant.io/integrations/http#hosting-files) `/config/www/images/huawei-solar` and ensure that the image size will not change.

![image](https://github.com/wlcrs/huawei_solar/assets/3251642/dd4f6e5a-c29e-4c1d-9d86-381c06865553)

# Colors for Entities within Dashboard Cards ##########

    Solar Forecast        :  Grey

    Batteries             : '#f06292'
    Batteries Capacity    : '#f06292'

    Batteries-In          : '#f06292'
    Batteries-Out         : '#4db6ac'

    Solar                 : '#ff9800'

    Inverter Active Power : Yellow

    Grid                  : '#488fc2'
    Grid In               : '#488fc2'
    Grid Out              : '#a280db'

    House / Load          :  MediumAquaMarine
    Non Fossil            : '#0f9d58'
    Individual One        : '#d0cc5b'
    Individual Two        : '#964cb5'
