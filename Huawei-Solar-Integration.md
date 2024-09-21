# Prerequisites

* Follow [recommendations](https://github.com/wlcrs/huawei_solar?tab=readme-ov-file#prerequisites) by the developers.
* Use `current firmware` versions (at least released in 2023 and later) on ALL connected Huawei Solar devices (e.g. inverter, power meter, batteries, Mod-Bus, ...).
* Use Huawei Solar [elevate permissions](https://github.com/wlcrs/huawei_solar?tab=readme-ov-file#installation) feature.<br>If necessary, [perform a password reset](https://support.huawei.com/enterprise/en/doc/EDOC1100136173/8aa1f88a/resetting-password) on your inverter.

Depending on the inverter model, the presence of a dongle and the firmware version, there are several ways on which the [Modbus-TCP](https://forum.huawei.com/enterprise/en/modbus-tcp-guide/thread/789585-100027) port can be exposed by your inverter.

Most reliable and the most straight forward approach and **strongly recommended** connection mode:

* [Connect to the inverter AP (SUN2000-<serial_no> WiFi)](https://github.com/wlcrs/huawei_solar/wiki/Connecting-to-the-inverter#connect-to-the-inverter-ap-sun2000-serial_no-wifi).
* [Use the built-in WiFi on your HA server](https://github.com/wlcrs/huawei_solar/wiki/Connecting-to-the-inverter#using-a-wifi-usb-stick-on-your-ha-server) to connect to the inverter AP.

# Installation

* Follow [Installation guide](https://github.com/wlcrs/huawei_solar?tab=readme-ov-file#installation) by the developers.
* **Again**: Use Huawei Solar [elevate permissions](https://github.com/wlcrs/huawei_solar?tab=readme-ov-file#installation) feature.

For an better overview and a more detailed description of the Huawei Solar Integration, please refer to the [Huawei Solar Wiki Pages](https://github.com/wlcrs/huawei_solar/wiki).

# Inverter polling frequency

By default the Huawei Solar Integration will poll the inverter for new values every 30 seconds.
**Consider to decrease the polling frequency** for inverter, power meter and/or batteries as low as possible.

The [proposed solution](https://github.com/wlcrs/huawei_solar?tab=readme-ov-file#prerequisites) to create automations for decreased polling frequency is not performing as expected.

[Proposed workarround](https://github.com/wlcrs/huawei_solar/discussions/718#discussioncomment-9804599) is working well with the following `const.py` (/config/custom_components/huawei_solar/const.py) settings:

```
INVERTER_UPDATE_INTERVAL = timedelta(seconds=3)
POWER_METER_UPDATE_INTERVAL = timedelta(seconds=3)
ENERGY_STORAGE_UPDATE_INTERVAL = timedelta(seconds=3)
UPDATE_TIMEOUT = timedelta(seconds=4)
```

In addition the Home Assistant (HA) [recorder](https://www.home-assistant.io/integrations/recorder/) settings should be modified like the following:

```
recorder:
  purge_keep_days: 14
  commit_interval: 20
```

