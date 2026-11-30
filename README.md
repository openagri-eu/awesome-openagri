# Awesome OpenAgri [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of open-source tools, platforms, datasets, and hardware outcomes developed within the [OpenAgri](https://github.com/openagri-eu) project.

*Inspired by [Bryce Johnston](https://github.com/brycejohnston)'s [`awesome-agriculture`](https://github.com/brycejohnston/awesome-agriculture) project. A special thanks to Bryce for cultivating open-source curation in agtech!*

The OpenAgri initiative focuses on empowering sustainable, data-driven, and open agriculture. 
This repository serves as a central index for all open-source deliverables, including software, hardware and datasets produced by the OpenAgri tech providers working on the various pilots of the project. 
You can read more about the OpenAgri pilots here https://horizon-openagri.eu/sustainable-innovation-pilots/ 
and here:  https://horizon-openagri.eu/external-sips/


---

## Contents

- [Platforms & Software](#platforms--software)
- [Data Models & APIs](#data-models--apis)
- [Datasets & AI Models](#datasets--ai-models)
- [Hardware & IoT Specs](#hardware--iot-specs)
- [Documentation](#documentation)
- [Standards & Interoperability](#standards--interoperability)
- [Contributing](#contributing)

---

## Platforms & Software

- [OpenAgri Prescription Map Editor (EDEN)](https://github.com/Eden-Library-AI/openagri_prescription_map_editor) -The editor creates variable-rate application maps by grouping areas with similar yield or crop vigour into management zones. Users import field data in GeoJSON, review the automatically generated zones on a satellite map, and set a target application rate for each zone in kg/ha or L/ha. The tool runs as a Windows desktop application or locally in a browser and exports the finished prescription map as GeoJSON or an ESRI Shapefile.
- [Visit Creation Algorithm](https://github.com/e-peltier18/Animal-visit-reporting/tree/main) - This SQL algorithm converts repeated UHF RFID detections into records of individual beef cattle visits to water troughs on pasture. Users can set the time gap that separates consecutive visits and the minimum duration a visit must meet to be recorded. Each record includes the animal’s tag ID, visit start and end times, and duration, allowing farmers to track how often each animal visits the trough and how long it stays.
- [Colorado Potato Beetle Detection](https://github.com/ilvo-openagri)  - This project provides software for capturing high-resolution drone images of potato fields and detecting Colorado potato beetles using YOLO. The collection includes trained models for beetle detection and potato plant segmentation, code for onboard image processing, and a CAD design for a drone-mounted Raspberry Pi enclosure. It also includes cloud services for storing images and flight records, with a web dashboard for exploring detection results.
- [OpenAgri Smart Irrigation Controller](https://gitlab.pcss.pl/openagri/openagri-smartirrigationcontroller) - Developed for OpenAgri’s potato and sugar beet pilot in Poland, the controller connects soil moisture sensors and irrigation equipment over LoRaWAN. Farmers can use its web dashboard to monitor field conditions, supervise watering remotely or let the controller carry out scheduled irrigation automatically. The software can run locally on farm hardware or use cloud services to incorporate weather forecasts.
- [Irrigation algorithms for potatoes and sugar beets](https://gitlab.pcss.pl/openagri/openagri-smartirrigationcontroller) - Scheduling component of the controller. These algorithms determine when to irrigate and how much water to apply. The edge algorithm compares field readings with soil moisture thresholds and calculates a dose based on the soil’s water-holding capacity and the irrigation equipment’s limits. The cloud algorithm also uses crop characteristics, evapotranspiration data and weather forecasts to adjust the dose, for example when rain is expected.
- [Compost Reasoning Engine](https://github.com/fedjo/monicompost) - MoniCompost uses temperature, moisture and oxygen readings to assess conditions in compost piles. It recommends actions such as turning a pile to improve aeration, adding water or mixing in dry, carbon-rich material. An optional farm calendar integration lets operators schedule these interventions.
- [AgriVision](https://github.com/GEvang/agrivision-pipeline) - AgriVision is an open-source computer-vision pipeline developed for the Co-AgriADS pilot to monitor olive groves and vineyards in Greece using drone imagery.  It generates orthophotos from drone images or accepts existing orthophotos, then analyses vegetation and assesses crop disease risk using OpenAgri’s Weather, Irrigation and Pest & Disease services. 
Farm teams can select analysis steps and download reports through a web dashboard. The accompanying pilot documentation describes the drone cameras, onboard processors and field data used in Co-AgriADS.
- AgriTwin - Prototype digital-twin platform for agricultural monitoring, data visualisation, reporting, and decision support.
- [SPOTIFLY](https://github.com/BSPOKEGR/spotifly) - Developed for the OpenAgri pilot in Lucena, Spain, SPOTIFLY helps olive growers monitor the olive fruit fly and olive moth and decide when to intervene.  The pilot uses cameras, sensors and AI-based image recognition to track insect activity in the field.  The repository provides the web application and backend services that bring together weather forecasts, pest-risk models and a digital farm calendar for recording activities by parcel.
- [iAgro](https://github.com/Agrobitsrl/PDM-fuzzymodel) - Developed by Agrobit for OpenAgri’s SmartCherry pilot, iAgro estimates daily pest and disease risk across 18 fruit, nut and vine crops, including cherries and grapes. The model uses fuzzy logic to combine temperature, humidity and rainfall with crop growth stages and pest biology, producing a risk score from 0 to 100 for each configured crop and threat. A CSV table and PDF report show how risk changes through the season, helping growers identify when to intensify field monitoring or consider treatment.
- [Pre-Configured Reporting Templates for PGI/DPO](https://github.com/Agrobitsrl/reporting-templates) - Developed by Agrobit for OpenAgri’s SmartCherry pilot, this Python tool combines farm data and report templates, both in JSON, to generate editable Word documents. The certification template records the production area, specifications, yield and product quality parameters for Protected Geographical Indication (PGI) and Protected Designation of Origin (PDO) reporting. A second template covers sustainability indicators such as resource use, energy, biodiversity and soil. Users can adapt either template to other products or regions by editing its JSON fields.
- [SheepCare](https://github.com/itdepartment-cnta/Sheepcare.git) - Developed by CNTA for OpenAgri’s dairy sheep pilot in Spain, SheepCare Edge uses portable sensor readings to help farmers identify when individual ewes are in heat and plan breeding.  The Windows application runs offline on the farm, stores readings locally and integrates with the OpenAgri Farm Calendar. Farmers can also synchronise readings with SheepCare Cloud when connectivity is available. The application source code is available under GPL-3.0. Estrus detection requires a proprietary model supplied separately by CNTA.
- [SFS SmartFeed Backend](https://github.com/inokron-doo/OA-Cloud-Backend) - Developed by Inokron for OpenAgri’s SmartFeed pilot, the backend collects and stores sensor readings from livestock feeding locations and shares them with the SmartFeed dashboard and other applications through a REST API.
It tracks feed levels, forecasts changes in feed availability and generates alerts using thresholds that can be set for each feeding location.
It also integrates with the OpenAgri Farm Calendar, OpenAgri Weather and MooHero animal-health collars.
- [SFS LoRa Concentrator Node Firmware](https://github.com/inokron-doo/OA-Concentrator) - Developed by Inokron for OpenAgri’s SmartFeed pilot, this firmware enables a single gateway to collect feed-monitoring measurements from multiple on-farm sensor nodes over LoRa. It checks incoming packets for transmission errors, decodes the readings and sends each measurement with its sensor ID to a local Raspberry Pi over a serial connection.
The repository includes the C source code and instructions for building and installing the firmware on the STM32-based SmartFeed board
- [SFS SmartFeed Edge Processing Software](https://github.com/inokron-doo/OA-LocalNodeREDsetup) - Developed by Inokron for OpenAgri’s SmartFeed pilot, this Node-RED software runs on an on-farm Raspberry Pi and converts laser distance readings into estimates of feed levels in livestock troughs. Farmers can monitor feed levels, temperature and humidity on a local dashboard and receive SMS alerts when feed runs low or conditions indicate heat stress. The software stores readings locally for 30 days and uploads them in batches to Azure IoT Hub when internet access is available
- [SFS SmartFeed Web App](https://github.com/inokron-doo/OA-Cloud-Frontend) - Developed by Inokron for OpenAgri’s SmartFeed pilot, this web dashboard lets livestock farmers monitor feed availability, manage feeding activities and review animal records. Built with React, TypeScript and Vite, it retrieves monitoring data and analytics from the SmartFeed backend through a REST API. Farmers can also open the OpenAgri Farm Calendar directly from the dashboard using the same sign-in. GitHub
- [SFS LoRa Sensor Node Firmware](https://github.com/inokron-doo/OA-Sensor) - Monitors feed levels, temperature, and humidity for LoRa-enabled livestock feeding systems.
- SCIBee Beehive Data Aggregator - Aggregates and organises hive and environmental sensor data across the SCIBee platform.
- [SCIBee Beehive Data Evaluator](https://github.com/mechatronery/scibee/blob/main/SCIBee_Evaluator/scibee_evaluator.md) - Uses a locally hosted Qwen language model to evaluate aggregated beehive observations, assess colony conditions and potential risks, and generate summaries with recommended actions.
- [SCIBee Community Data Hub](https://github.com/mechatronery/scibee/blob/main/SCIBee_Community/scibee_community.md) - Provides a modular platform for collecting and sharing anonymous community observations on blooming, meadow management, Varroa mite detections, and planned pesticide spraying relevant to beekeeping.

## Data Models & APIs

No tools are currently listed in this category.

## Datasets & AI Models

- [OpenAgri Vineyard Image Dataset](https://zenodo.org/records/19698544) - Annotated vineyard imagery for yield estimation, disease detection, and canopy analysis.
- [Pre-final AI models for yield estimation, disease detection, and vigour estimation](https://zenodo.org/records/19698544) - YOLO-based vineyard models for grape-cluster detection, disease symptoms, and canopy-vigour assessment.
- [Annual Composting Cycle](https://zenodo.org/records/18984012) - Time-series sensor measurements from two compost piles during fermentation.
- Canopy Biometrics Model - Processes 3D point clouds to estimate canopy geometry and derive variable-rate spraying recommendations.
- [Frost Injury Alert Model](https://github.com/Agrobitsrl/FD-freezinginjury) - Evaluates crop vulnerability by growth stage and temperature to provide freezing-injury alerts.
- [SCC classification](https://github.com/itdepartment-cnta/Sheepcare.git) - Machine-learning module for sheep-monitoring data and automated livestock-management decisions.

## Hardware & IoT Specs

- [UHF RFID smart case](https://github.com/e-peltier18/Animal-visit-reporting/tree/main) - RFID reader system for automated animal identification and visit tracking.
- [Custom 3D printed enclosure - Drone-Mounted Edge Computing Enclosure](https://github.com/ilvo-openagri) - 3D-printed UAV enclosure for edge-computing and sensing components.
- [SFS LoRa Sensor Network Node](https://github.com/inokron-doo/OA-HWcomponents) - Dual-role LoRa node for feed-level and microclimate monitoring.
- [SCIBee Entrance System](https://github.com/mechatronery/scibee/blob/main/SCIBee_Entrance/scibee_entrance_system.md) - Integrates infrared-based honeybee traffic monitoring across 17 entrance tunnels, motorised entrance control, and AI-powered image capture using an ESP32-S3-EYE camera for subsequent Varroa mite analysis.
- [SCIBee Base Control System](https://github.com/mechatronery/scibee/blob/main/SCIBee_Base/scibee_base_control_system.md) - Monitors beehive weight, internal environmental conditions, and electrical parameters across three hives, and supports automated formic-acid treatment.
- [SCIBee Beehive Base Structure](https://github.com/mechatronery/scibee/blob/main/SCIBee_Base/scibee_base_stand.md) - Provides a structural platform for three honeybee colonies and a separate control-system hive, integrating load cells for hive weighing and a solar power supply.

## Documentation

- [Edge based smart irrigation system architecture](https://ligit.pit.lukasiewicz.gov.pl/openagri) - Edge-computing architecture for sensor-driven irrigation monitoring, control, and water-use efficiency.
- [MOSIC – Modular Open-Source Irrigation Controller](https://github.com/altsol/mosic) - Modular irrigation-management solution for monitoring and controlling precision-irrigation systems.
- [Somatic Cell Count](https://doi.org/10.5281/zenodo.22748856) - Data resource of somatic-cell-count records and metadata for dairy health and mastitis monitoring.
- [Estrus detection](https://doi.org/10.5281/zenodo.22748342) - Data resource of estrus observations and metadata for reproductive-status classification.
- [SCIBee Honeybee Entrance Corridor Image Dataset](https://ieee-dataport.org/documents/scibee-honeybee-entrance-corridor-image-dataset-object-detection-precision-beekeeping) - Provides 1,879 field-acquired images of honeybees in a beehive entrance corridor, annotated with COCO-format bounding boxes.

## Standards & Interoperability

No tools are currently listed in this category.

## Contributing

Contributions, fixes, and additions are welcome! Please read the [Contributing Guidelines](CONTRIBUTING.md) before submitting a pull request.
