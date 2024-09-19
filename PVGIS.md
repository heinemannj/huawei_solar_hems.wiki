# What is PVGIS?

Photovoltaic Geographical Information System ([PVGIS](https://re.jrc.ec.europa.eu/pvg_tools/en/tools.html#api_5.2)) is a web site that gives you information about solar radiation and PhotoVoltaic (PV) system performance. You can use PVGIS to calculate how much energy you can get from different kinds of PV systems at nearly any place in the world, except the North and South Poles.

![image](https://github.com/user-attachments/assets/3079d39d-d80b-4562-87e6-3365c8292f9c)

# What PVGIS do

- How much electricity could photovoltaics produce where I live?
- How does production change over the year?
- How much does a battery help to use all the electricity produced?

# Key Features

- [Free and open access](https://re.jrc.ec.europa.eu/pvg_tools/en/tools.html#api_5.2) to photovoltaic (PV) electricity generation potential for different technologies and configurations.
- Available in English, French, Italian, Spanish and German.
- No registration.
- Extensive supporting [documentation](https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/getting-started-pvgis/pvgis-user-manual_en).
- First time user? Check out the [Getting started](https://joint-research-centre.ec.europa.eu/want-make-best-solar-energy-where-you-live/getting-started-pvgis_en) section.
- APIs for fast, automated access needs.
- Maps of solar resource and PV potential, by country or region, in ready to print files.

# Coverage of Solar Radiation Databases

In some areas we don't yet have the necessary data, especially solar radiation data. If you choose a place where there are no data, you will get a message in red to the right of the map, saying "Location without data". In some areas we have data on the terrain but not solar radiation, so you can download the horizon height but nothing else. Then the warning will be: "Location without radiation data. Just horizon data available". The next shows a map of the extent of the different solar radiation data sets used in PVGIS.

![image](https://github.com/user-attachments/assets/c7ab0b2a-48fd-4435-9719-093fa8144370)

# Calculating grid-connected PV system performance

Photovoltaic systems convert the energy of sunlight into electric energy. Although PV modules produce direct current (DC) electricity, often the modules are connected to an Inverter which converts the DC electricity into AC, which can then be used locally or sent to the electricity grid. This type of PV system is called grid-connected PV. The calculation of the energy production assumes that all the energy that is not used locally can be sent to the grid.

## Input data

![image](https://github.com/user-attachments/assets/dd4fc4fb-09bd-4af4-a555-e9a886192adb)

|Input field|Description|
|---|---|
|Solar radiation database|![image](https://github.com/user-attachments/assets/16acaf82-5569-48c5-a59d-45912b09952f)|
|PV Technology|![image](https://github.com/user-attachments/assets/6f05ced9-bbba-460b-9f8c-bf5cf259dd73)|
|Installed peak power|This is the power that the manufacturer declares that the PV array can produce under standard test conditions (STC).|
|System loss|The estimated system losses are all the losses in the system, which cause the power actually delivered to the electricity grid to be lower than the power produced by the PV modules. There are several causes for this loss, such as losses in cables, power inverters, dirt (sometimes snow) on the modules and so on. Over the years the modules also tend to lose a bit of their power, so the average yearly output over the lifetime of the system will be a few percent lower than the output in the first years.|
|Mounting position|![image](https://github.com/user-attachments/assets/6770857c-441d-4faa-b172-0d571bd54bf5)|
|Slope of PV modules|![image](https://github.com/user-attachments/assets/2564dee9-ebb2-4508-9373-8a768d963070)|
|Azimuth (orientation) of PV modules|![image](https://github.com/user-attachments/assets/2e23f11c-aa45-4dfd-81d2-c2a8fc1b3627)|
|Optimizing slope (and maybe azimuth)|Do not activate|
|PV electricity cost calculation|tbd|

## Output data

The outputs of the calculation consist of annual average values of energy production and in-plane solar irradiation, as well as graphs of the monthly values.

![image](https://github.com/user-attachments/assets/a97e77b8-1887-4465-8326-e3ea00c199a3)