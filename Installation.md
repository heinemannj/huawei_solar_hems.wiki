# General

Follow below **prerequisites** and **installation** guides strictly!

* **Step by step**.
  * There are several **dependencies between EMHASS and deployed sensors**.
  * **Control** Home Assistant (HA) System and Integrations **Logs regulary**.

# Prerequisites

**All** below listed

* [Environment](Environment),
* [Advanced configuration](#advanced-configuration),
* [HACS](#hacs),
* [Add-ons](#add-ons),
* [Integrations](#integrations),
* [Lovelace Cards](#lovelace-cards) and
* [Custom Sensors](#custom-sensors)
* [Automations](#automations)
* [Dashboards](#dashboards)

**must be installed** following the installation notes.

## Environment

[Recommendations for a reliable HomeLab](Environment) including

* Network,
* Home Assistant (HA) hardware and
* HAOS setup.

## Advanced configuration

While you can configure most of HA from the HA user interface, for [Huawei Solar HEMS](https://github.com/heinemannj/huawei_solar_hems) you **need to have access to files and to edit HA** [configuration.yaml](https://www.home-assistant.io/docs/configuration/) **file** and potentially provided templates.

Follow HA [documentation](https://www.home-assistant.io/docs/) strictly, especially:

* [Access to files](https://www.home-assistant.io/common-tasks/os/#configuring-access-to-files)
* [Editing configuration.yaml](https://www.home-assistant.io/docs/configuration/#editing-configurationyaml)
* [Validating the configuration](https://www.home-assistant.io/docs/configuration/#validating-the-configuration)
* [Reloading the configuration to apply changes](https://www.home-assistant.io/docs/configuration/#reloading-the-configuration-to-apply-changes)
* [Troubleshooting the configuration](https://www.home-assistant.io/docs/configuration/#troubleshooting-the-configuration)

## HACS

[Home Assistant’s Community Store](https://hacs.xyz/) to be installed as recommended by the developers.

* Follow [installation guide](https://www.home-assistant.io/blog/2024/08/21/hacs-the-best-way-to-share-community-made-projects/#how-to-install).
* Support only by HACS developers.

## Add-ons

`Add-ons` to be installed via `HA` [Add-on store](https://www.home-assistant.io/addons/) as recommended by the developers.

* Support only by Add-on developers.

Accessible under:

* Settings -> Add-ons -> Add-on store -> Repositories -> Manage add-on repositories
* Settings -> Add-ons -> Add-on store -> Repositories

|Name|Installation|Configuration|Description|
|:---|:---:|:---|:---|
|<sup><sub><a name="a1">[EMHASS](https://github.com/davidusb-geek/emhass-add-on)</a>|<sup><sub>HA|<sup><sub>[Detailed overview](EMHASS-Add‐on#configuration-parameters)|<sup><sub>HA Add-on for the EMHASS module: Energy Management for Home Assistant.|

1. Install all above Add-ons with `HA` Add-on store.
2. Start the configuration flows.

## Integrations

`Integrations` to be installed via `HACS` and/or `HA` integration store as recommended by the developers.

* Support only by integration developers.

Accessible under:

* HACS -> Custom repositories
* Settings -> Devices & services -> Add integration -> Select brand

|Name|Installation|Configuration|Description|
|:---|:---:|:---|:---|
|<sup><sub><a name="i1">[Huawei Solar](https://github.com/wlcrs/huawei_solar)</a>|<sup><sub>HACS|<sup><sub>[Detailed overview](Huawei-Solar-Integration)|<sup><sub>HA integration for Huawei Solar inverters via Modbus.|
|<sup><sub><a name="i2">[Solcast](https://github.com/BJReplay/ha-solcast-solar)</a>|<sup><sub>HACS|<sup><sub>[Detailed overview](Solcast-Integration)|<sup><sub>HA Solcast PV Solar Forecast Integration.|
|<sup><sub><a name="i3">[EPEXSpot](https://github.com/mampfes/ha_epex_spot)</a>|<sup><sub>HACS|<sup><sub>[Detailed overview](EPEXSpot-Integration)|<sup><sub>Add EPEXSpot data to HA.|
|<sup><sub><a name="i4">[Sun2](https://github.com/pnbruckner/ha-sun2)</a>|<sup><sub>HACS|<sup><sub>[Detailed overview](Sun2-Integration)|<sup><sub>HA Sun2 sensor.|
|<sup><sub><a name="i5">[Multiscrape](https://github.com/danieldotnl/ha-multiscrape)</a>|<sup><sub>HACS|<sup><sub>YAML packages|<sup><sub>HA custom component for scraping (html, xml or json) multiple values (from a single HTTP request) with a separate sensor/attribute for each value. Support for (login) form-submit functionality.|
|<sup><sub><a name="i6">[Electricity Maps](https://www.home-assistant.io/integrations/co2signal/)</a>|<sup><sub>HA|<sup><sub>[Detailed overview](Electricity-Maps-Integration)|<sup><sub>Queries the [Electricity Maps](https://www.electricitymaps.com/) API for the CO2 intensity of a specific region.|
|<sup><sub><a name="i7">[RESTful](https://www.home-assistant.io/integrations/rest/)</a>|<sup><sub>HA|<sup><sub>YAML packages|<sup><sub>The rest sensor platform is consuming a given endpoint which is exposed by a [RESTful API](https://en.wikipedia.org/wiki/Representational_state_transfer) of a device, an application, or a web service.|
|<sup><sub><a name="i8">[Season](https://www.home-assistant.io/integrations/season)</a>|<sup><sub>HA|<sup><sub>[Detailed overview](Season-Integration)|<sup><sub>The season integration will provide the current astronomical or meteorological season (Spring, Summer, Autumn, Winter) as a sensor.|

1. Download above integrations with `HACS`if required.
2. Restart HA.
3. Install all above integrations with `HA` integration store.
4. Start the configuration flows.

## Lovelace Cards 

`Custom Cards` to be installed via `HACS` as recommended by the card developers.

* No support by "Huawei Solar HEMS", "Huawei Solar", "Solcast", "EPEXSpot" integrations and EMHASS Add-on.

Accessible under:

* HACS -> Custom repositories

|Name|Installation|Description|
|:---|:---:|:---|
|<sup><sub><a name="c1">[custom:card-mod 3](https://github.com/thomasloven/lovelace-card-mod)</a>|<sup><sub>HACS|<sup><sub>Allows you to apply CSS styles to various elements of the Home Assistant frontend.|
|<sup><sub><a name="c2">[custom:layout-card](https://github.com/thomasloven/lovelace-layout-card)</a>|<sup><sub>HACS|<sup><sub>Get more control over the placement of lovelace cards.
|<sup><sub><a name="c3">[vertical-stack](https://www.home-assistant.io/dashboards/vertical-stack/)</a>|<sup><sub>N/A|<sup><sub>Group multiple cards so they always sit in the same column.
|<sup><sub><a name="c4">[horizontal-stack](https://www.home-assistant.io/dashboards/horizontal-stack/)</a>|<sup><sub>N/A|<sup><sub>Group multiple cards, so they always sit in the same line.
|<sup><sub><a name="c5">[custom:vertical-stack-in-card](https://github.com/ofekashery/vertical-stack-in-card)</a>|<sup><sub>HACS|<sup><sub>Group multiple cards into a single sleek card.
|<sup><sub><a name="c6">[custom:hourly-weather](https://github.com/decompil3d/lovelace-hourly-weather)</a>|<sup><sub>HACS|<sup><sub>Hourly weather card for Home Assistant.
|<sup><sub><a name="c7">[custom:power-flow-card-plus](https://github.com/flixlix/power-flow-card-plus)</a>|<sup><sub>HACS|<sup><sub>Display current `power`, gas, and water usage in a display that matches the official Energy Distribution card.
|<sup><sub><a name="c8">[custom:energy-flow-card-plus](https://github.com/flixlix/energy-flow-card-plus)</a>|<sup><sub>HACS|<sup><sub>Display current `energy`, gas, and water usage in a display that matches the official Energy Distribution card. 
|<sup><sub><a name="c9">[gauge](https://www.home-assistant.io/dashboards/gauge/)</a>|<sup><sub>N/A|<sup><sub>The Gauge card is a basic card that allows visually seeing sensor data.
|<sup><sub><a name="c10">[custom:apexcharts-card](https://github.com/RomRider/apexcharts-card)</a>|<sup><sub>HACS|<sup><sub>A higly customizable graph card.
|<sup><sub><a name="c11">[custom:mushroom](https://github.com/piitaya/lovelace-mushroom)</a>|<sup><sub>HACS|<sup><sub>Mushroom is a collection of cards for Home Assistant Dashboard UI.
|<sup><sub><a name="c12">[picture-elements](https://www.home-assistant.io/dashboards/picture-elements/)</a>|<sup><sub>N/A|<sup><sub>Position icons or text and even services on an image based on coordinates.
|<sup><sub><a name="c13">[custom:bar-card](https://github.com/custom-cards/bar-card)</a>|<sup><sub>HACS|<sup><sub>Customizable Animated Bar card.
|<sup><sub><a name="c14">[custom:auto-entities](https://github.com/thomasloven/lovelace-auto-entities)</a>|<sup><sub>HACS|<sup><sub>Automatically populate lovelace cards with entities matching certain criteria.
|<sup><sub><a name="c15">[custom:fold-entity-row](https://github.com/thomasloven/lovelace-fold-entity-row)</a>|<sup><sub>HACS|<sup><sub>Fold away and hide rows in lovelace [entities](https://www.home-assistant.io/lovelace/entities/) cards.
|<sup><sub><a name="c16">[custom:stack-in-card](https://github.com/custom-cards/stack-in-card)</a>|<sup><sub>HACS|<sup><sub>It allows to group multiple cards into one card without the borders. By default, it will stack everything vertically.
|<sup><sub><a name="c17">[custom:multiple-entity-row](https://github.com/benct/lovelace-multiple-entity-row)</a>|<sup><sub>HACS|<sup><sub>Show multiple entity states, attributes and icons on entity rows in Home Assistant's Lovelace UI.
|<sup><sub><a name="c18">[custom:tabbed-card](https://github.com/kinghat/tabbed-card)</a>|<sup><sub>HACS|<sup><sub>A custom card for home assistant that utilizes tabs to segregate individual cards.
|<sup><sub><a name="c19">[custom:sunsynk-power-flow-card](https://github.com/slipx06/sunsynk-power-flow-card)</a>|<sup><sub>HACS|<sup><sub>An animated Home Assistant card to emulate the power flow.

1. Download all above Custom Cards with `HACS`.
2. Restart HA.

Potentially a couple of Custom Cards are missing in above listing.
Please crosscheck and report in [Huawei Solar Dashboard Discussion](https://github.com/wlcrs/huawei_solar/discussions/355).

## Huawei Solar HEMS

At the moment there is no possibility to publish

* YAML [packages](https://www.home-assistant.io/docs/configuration/packages/),
* YAML [dashboards](https://www.home-assistant.io/dashboards/dashboards/#using-yaml-for-the-overview-dashboard) and
* the contents of the WWW folder.

You have to deploy manually until all types of required code can be published via [HACS](https://www.hacs.xyz/docs/publish/) or [Blueprint](https://www.home-assistant.io/docs/blueprint) ([Vision](https://github.com/home-assistant/architecture/discussions/1027#discussioncomment-10693934)):

1. Ensure that a fresh **HA backup** is available.
2. Download project [code](https://github.com/heinemannj/huawei_solar_hems/archive/refs/heads/main.zip) or [release](https://github.com/heinemannj/huawei_solar_hems/archive/refs/heads/main.zip).
3. Unzip the downloaded archive.

|Source|Destination|Description|
|:---|:---|:---|
|`<config>/ui-lovelace.yaml`|`<config>`|[Using YAML for dashboards.](https://www.home-assistant.io/dashboards/dashboards/#using-yaml-for-the-overview-dashboard)|
|`<config>/customize.yaml`|`<config>`|[Customize entities.](https://www.home-assistant.io/integrations/homeassistant/#manual-customization)|
|`<config>/customize_glob.yaml`|`<config>`|[Customize entities matching a pattern.](https://www.home-assistant.io/integrations/homeassistant/#manual-customization)|
|`<config>/blueprints`|`<config>`|**Automation** [blueprints](https://www.home-assistant.io/docs/automation/using_blueprints/).|
|`<config>/custom_templates`|`<config>`|[Reusable Jinja templates](https://www.home-assistant.io/docs/configuration/templating/#reusing-templates) used in cards and [template sensors](https://www.home-assistant.io/integrations/template/).|
|`<config>/dashboards`|`<config>`|**YAML dashboards** as defined in `ui-lovelace.yaml`.|
|`<config>/packages`|`<config>`|**Automations**, **custom sensors** and integration [packages](https://www.home-assistant.io/docs/configuration/packages/).|
|`<config>/themes/dashboards.yaml`|`<config>`|Ha [frontend](https://www.home-assistant.io/integrations/frontend/#defining-themes) **Card-Mod theme** (css styles).|
|`<config>/www/images`|`<config>`|Background **images** for dashboards.|

4. Upload all above to your HA `<config>` folder.

### Custom Sensors

`Huawei Solar` integration only exposes the information and functions made available by Huawei Solar inverters firmware, directly via one of its Modbus interfaces in Home Assistant.

But under specific conditions Inverter, Battery and Power Meter figures do not fit together and/or are incomplete.

A couple of adaptations are required to archieve an reliable reporting and monitoring:

|Integration|Custom sensors|Subfolder|Package name|Configuration|Description|
|:---|:---|:---:|:---|:---|:---|
|<sup><sub>[EMHASS](#a1)|<sup><sub><a name="s1">xxx</a>|<sup><sub>packages |<sup><sub>[emhass.yaml](https://github.com/heinemannj/huawei_solar_hems/blob/main/config/packages/emhass.yaml)||<sup><sub>xxx|
|<sup><sub>[EPEXSpot](#i3)|<sup><sub><a name="s1">xxx</a>|<sup><sub>packages |<sup><sub>[epexspot.yaml](https://github.com/heinemannj/huawei_solar_hems/blob/main/config/packages/epexspot.yaml)||<sup><sub>xxx|
|<sup><sub>[Huawei Solar](#i1)|<sup><sub><a name="s1">Solar Yield</a>|<sup><sub>packages |<sup><sub>[huawei-solar-yield.yaml](https://github.com/heinemannj/huawei_solar_hems/blob/main/config/packages/huawei-solar-yield.yaml)||<sup><sub>[Yield of solar panels](https://github.com/wlcrs/huawei_solar/wiki/Daily-Solar-Yield) and required corrections for efficiency losses or overproduction by the inverter.|
|<sup><sub>[Huawei Solar](#i1)|<sup><sub><a name="s2">Battery Status</a>|<sup><sub>packages |<sup><sub>[huawei-solar-battery-card.yaml](https://github.com/heinemannj/huawei_solar_hems/blob/main/config/packages/huawei-solar-battery-card.yaml)||
|<sup><sub>[Huawei Solar](#i1)|<sup><sub><a name="s3">Battery Corrections</a>|<sup><sub>packages |<sup><sub>[huawei-solar-battery-correction.yaml](https://github.com/heinemannj/huawei_solar_hems/blob/main/config/packages/huawei-solar-battery-correction.yaml)||
|<sup><sub>[Huawei Solar](#i1)|<sup><sub><a name="s4">Diagnostics</a>|<sup><sub>packages |<sup><sub>[huawei-solar-diagnostic.yaml](https://github.com/heinemannj/huawei_solar_hems/blob/main/config/packages/huawei-solar-diagnostic.yaml)||
|<sup><sub>[Huawei Solar](#i1)|<sup><sub><a name="s5">Power Flows</a>|<sup><sub>packages |<sup><sub>[huawei-solar-power-flow-card.yaml](https://github.com/heinemannj/huawei_solar_hems/blob/main/config/packages/huawei-solar-power-flow-card.yaml)||
|<sup><sub>[Huawei Solar](#i1)|<sup><sub><a name="s6">Energy Flows</a>|<sup><sub>packages |<sup><sub>[huawei-solar-energy-flow-card.yaml](https://github.com/heinemannj/huawei_solar_hems/blob/main/config/packages/huawei-solar-energy-flow-card.yaml)||
|<sup><sub>[Solcast Solar](#i2)|<sup><sub><a name="s7">Remaining Solar Forecast</a>|<sup><sub>packages |<sup><sub>[solcast-solar.yaml](https://github.com/heinemannj/huawei_solar_hems/blob/main/config/packages/solcast-solar.yaml)||<sup><sub>Improvements to archive the most accurate [remaining solar forecast actually (this minute)](https://community.home-assistant.io/t/solcast-global-solar-power-forecast-integration/334681/173)|
|<sup><sub>[Sun2](#i4)|<sup><sub><a name="s1">xxx</a>|<sup><sub>packages |<sup><sub>[sun2.yaml](https://github.com/heinemannj/huawei_solar_hems/blob/main/config/packages/sun2.yaml)||<sup><sub>xxx|
|<sup><sub>N/A|<sup><sub><a name="s1">xxx</a>|<sup><sub>packages |<sup><sub>[tibber.yaml](https://github.com/heinemannj/huawei_solar_hems/blob/main/config/packages/tibber.yaml)||<sup><sub>xxx|

5. Modify your [configuration.yaml](https://www.home-assistant.io/docs/configuration/) by including:

* [packages](https://www.home-assistant.io/docs/configuration/packages/)

```
    homeassistant:
      packages:
        emhass: !include packages/emhass.yaml
        epexspot: !include packages/epexspot.yaml
        heating_pump_sg_ready_control: !include packages/heating-pump-sg-ready-control.yaml
        huawei_solar_yield: !include packages/huawei-solar-yield.yaml
        huawei_solar_battery_card: !include packages/huawei-solar-battery-card.yaml
        huawei_solar_battery_correction: !include packages/huawei-solar-battery-correction.yaml
        huawei_solar_diagnostic: !include packages/huawei-solar-diagnostic.yaml
        huawei_solar_power_flow_card: !include packages/huawei-solar-power-flow-card.yaml
        huawei_solar_energy_flow_card: !include packages/huawei-solar-energy-flow-card.yaml
        solcast_solar: !include packages/solcast-solar.yaml
        sun2: !include packages/sun2.yaml
        tibber: !include packages/tibber.yaml
```

### Automations

Energy management, control and monitoring requires automation to **synchronize all EMS components**:

|Automation|Subfolder|Package name|Configuration|Description|
|:---|:---:|:---|:---|:---|
|<sup><sub>automation.emhass_naive_mpc_optim_forecast|<sup><sub>packages|<sup><sub>[emhass.yaml](https://github.com/heinemannj/huawei_solar_hems/blob/main/config/packages/emhass.yaml)||<sup><sub>xxx|
|<sup><sub>automation.huawei_solar_batteries_charge_discharge_control|<sup><sub>blueprints/automation|<sup><sub>[huawei-solar-batteries-charge-discharge-control.yaml](https://github.com/heinemannj/huawei_solar_hems/blob/main/config/packages/huawei-solar-batteries-charge-discharge-control.yaml)|<sup><sub>Blueprint|<sup><sub>xxx|
|<sup><sub>automation.huawei_solar_inverter_ventilation_control|<sup><sub>blueprints/automation|<sup><sub>[huawei-solar-inverter-ventilation-control.yaml](https://github.com/heinemannj/huawei_solar_hems/blob/main/config/packages/huawei-solar-inverter-ventilation-control.yaml)|<sup><sub>Blueprint|<sup><sub>xxx|
|<sup><sub>automation.huawei_solar_room_venting_control|<sup><sub>blueprints/automation|<sup><sub>[huawei-solar-room-venting-control.yaml](https://github.com/heinemannj/huawei_solar_hems/blob/main/config/packages/huawei-solar-room-venting-control.yaml)|<sup><sub>Blueprint|<sup><sub>xxx|
|<sup><sub>automation.heating_pump_sg_ready_control|<sup><sub>blueprints/automation|<sup><sub>[heating-pump-sg-ready-control.yaml](https://github.com/heinemannj/huawei_solar_hems/blob/main/config/packages/heating-pump-sg-ready-control.yaml)|<sup><sub>Blueprint|<sup><sub>xxx|
|<sup><sub>automation.epex_spot_fetch_data|<sup><sub>packages|<sup><sub>[epexspot.yaml](https://github.com/heinemannj/huawei_solar_hems/blob/main/config/packages/emhass.yaml)||<sup><sub>xxx|
|<sup><sub>automation.solcast_pv_forecast_api_update|<sup><sub>packages|<sup><sub>[solcast-solar.yaml](https://github.com/heinemannj/huawei_solar_hems/blob/main/config/packages/emhass.yaml)||<sup><sub>xxx|

* No additional installation steps, because required [automations](https://www.home-assistant.io/docs/automation/yaml/) are included in above package files.

### Dashboards

6. Modify your [configuration.yaml](https://www.home-assistant.io/docs/configuration/) by including:

* [lovelace](https://www.home-assistant.io/dashboards/dashboards/#using-yaml-for-the-overview-dashboard)
* [frontend](https://www.home-assistant.io/integrations/frontend/#defining-themes)
* [customize](https://www.home-assistant.io/integrations/homeassistant/#manual-customization)
* [customize_glob](https://www.home-assistant.io/integrations/homeassistant/#manual-customization)

```
lovelace: !include ui-lovelace.yaml
frontend:
  themes: !include_dir_merge_named themes
homeassistant:
  customize: !include customize.yaml
  customize_glob: !include customize_glob.yaml
```

7. Restart HA.
