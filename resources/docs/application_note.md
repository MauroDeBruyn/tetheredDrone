# Tethered GeoDrone X4L as an Aerial LoRa/5G Base Station for Forestry Vehicles

**Bachelor's Thesis Elektronica-ICT 2026-2027**

| | |
|---|---|
| **Author** | Mauro De Bruyn |
| **PXL Coach** | Frederik Vreys |
| **Supervisor** | Tauno Tepsa |
| **Company** | Lapland University of Applied Sciences |

Repository: [github.com/MauroDeBruyn/tetheredDrone](https://github.com/MauroDeBruyn/tetheredDrone)

---

## Table of Contents

1. [Abstract](#abstract)
2. [Reading Guide](#1-reading-guide)
3. [Introduction](#2-introduction)
   - [2.1 Problem Definition and Context](#21-problem-definition-and-context)
   - [2.2 Research Question](#22-research-question)
   - [2.3 Expected End Product and Added Value](#23-expected-end-product-and-added-value)
   - [2.5 System Flow](#25-system-flow)
4. [Materials and Methods](#3-materials-and-methods)
   - [3.1 Research Methods](#31-research-methods)
   - [3.2 Source Selection](#32-source-selection)

---

## Abstract

This application note presents the design and implementation of a tether-powered upgrade for the GeoDrone X4L unmanned aircraft system (UAS). The UAS functions as an aerial LoRa/5G communication node, connected to a ground station through an optical fiber cable and supplied with continuous power through a tether.

Forestry research often takes place in remote areas where reliable communication and rapid deployment are difficult. Battery powered UAS platforms are limited by flight time, especially in cold Arctic conditions, while conventional communication infrastructure like a tower can be impractical to install. The main research question is therefore how a tether-powered aerial LoRa/5G node can extend communication coverage for forestry vehicles and research equipment while remaining quick to deploy in remote environments.

The GeoDrone X4L manual was used as the primary source for selecting compatible modifications and defining the electrical and communication constraints of the existing UAS. Component availability and Arctic operating conditions further influenced the selected materials and design choices.

The resulting system integrates a tethered power supply, an optical fiber ground link, and LoRa/5G communication modules on the GeoDrone X4L. Testing focused on communication coverage, ease of deployment, possible interference between the 5G module and the UAS remote control link, and the influence of Arctic conditions.

The project resulted in a functional, rapidly deployable aerial communication platform that can operate independently of onboard battery capacity. The modular design also allows the platform to be adapted for other communication applications.

In the future, the system can support larger forestry research campaigns, improve connectivity in remote Arctic regions, and serve as a scalable template for tether-powered aerial communication nodes.

---

## 1 Reading Guide

This application note documents the upgrade of a UAS into a tether-powered aerial LoRa/5G communication platform for remote forestry research.

The introduction defines the communication and endurance problem in remote Arctic environments, while the materials and methods section explain how technical documentation, available hardware and real world tests guided the design of the project.

The results present the tethered powered system, data ground link, LoRa/5G communication, and their integrations into the existing UAS. The discussion reflects on the results of Arctic operating conditions, electromagnetic interference and practical deployment in remote areas.

## 2 Introduction

### 2.1 Problem Definition and Context

Remote forestry research often takes place in remote areas. These areas have limited digital coverage. The current situation is not ideal, there is an existing mobile trailer which researchers need to bring to the testing field. This trailer houses communication signals like 5G. Unfortunately its antenna does not reach above the trees which makes its reach to forestry devices very limited, because of the trees the signal does not reach further than 50 meters through the forest. However, a stable, rapidly deployable and reliable connection between on-site devices and remote researchers is crucial for research. This project investigates the conversion of a commercially available UAS, into a tether-powered aerial LoRa/5G base station.

The existing GeoDrone X4L is currently owned by Lapin AMK. It was previously used for aerial mapping. A crash damaged several crucial and expensive parts of the mapping system. Since the gimbal and therefore aerial mapping equipment was severely damaged it did not make sense for the university to replace these parts. Instead they wanted to use the UAS for different projects. This UAS is from 2018 and has outdated hardware and software. This project investigates which components can be upcycled and which need to be replaced or upgraded.

Conventional communication infrastructure, such as antenna towers, is not always a cost-effective or practical option in remote areas, while battery-powered UAS platforms are limited by flight time. A tethered UAS can address this problem by providing continuous power and a reliable data link to a ground station, while carrying LoRa and 5G modules to cover the entire research area.

**The tethered aerial LoRa/5G base station offers the following potential advantages:**

- **Improved coverage:** Aerial placement of the communication node can improve line-of-sight communication with forestry vehicles and potentially provide better coverage than a conventional ground-based node.
- **Continuous power:** The tether supplies continuous power to the UAS, reducing dependence on limited battery capacity.
- **Reliable data link:** The connection to the ground station provides a stable data link for communication and data transfer.
- **Rapid deployment:** The system can be deployed quickly in remote areas where permanent communication infrastructure is impractical.
- **Cold weather operation:** Continuous power from the ground eliminates the impact of reduced battery performance during winter forestry projects.

**This approach is relevant for the following groups:**

- **Forestry researchers:** They can use this system to maintain a reliable connection between on-site devices, forestry vehicles, and remote researchers.
- **Field teams:** They benefit from a rapidly deployable device that does not require a permanent infrastructure.
- **Organisations operating in remote or Arctic environments:** They gain a practical connectivity option in areas where conventional networks are difficult or costly to deploy.
- **Lapin AMK:** The converted GeoDrone X4L provides a reusable platform for future forestry, Arctic, and remote communication projects.

### 2.2 Research Question

Based on the problem statement, the following main research question and sub research questions guide this project.

#### 2.2.1 Main research question

The existing ground based communication setup provides limited coverage through the forest. The main research question focuses on the extent to which an aerial LoRa/5G base station can improve this coverage:

> *To what extent does a tether-powered aerial LoRa/5G base station increase the coverage area of a forestry research area?*

#### 2.2.2 Sub-research questions

**SRQ1**

To determine whether the 5G module affects the operation of the UAS, the following sub-research question is formulated:

> *What is the influence of the 5G module on the reliability of the connection between the UAS and its remote controller?*

**SRQ2**

Because the GeoDrone X4L uses outdated proprietary hardware and software, the project investigates whether its existing electronics can be reused with a modern open-source flight controller:

> *To what extent can the existing electronics of the UAS be upcycled to operate with an open source flight controller?*

**SRQ3**

Forestry projects are continued throughout the winter. The system must remain reliable in cold Arctic conditions. Therefore, the influence of these conditions on the tethered UAS and its communication link are investigated:

> *How do Arctic conditions influence the performance and reliability of the tethered UAS and its LoRa/5G communication?*

### 2.3 Expected End Product and Added Value

The expected end product is a documented and tested prototype consisting of a converted GeoDrone X4L with a tethered connection and a LoRa/5G base station. The drone's ground station provides a data connection to capture all data from the test field and an easy-to-use power connection.

The system should demonstrate that reliable, continuous power and an optical fiber data link can be provided between the ground station and the UAS.

The final result will include the selected hardware, modifications to the GeoDrone X4L, test methods, measured results, technical limitations, and recommendations for further development. Where possible, the prototype will be tested under realistic Arctic conditions to evaluate its deployment time, communication performance and operational reliability.

The end product provides value for forestry researchers and field teams by offering a rapidly deployable communication solution.

### 2.5 System Flow

<!-- Add the system flow diagram here, for example: ![System flow](images/system-flow.png) -->

```mermaid
flowchart LR
    subgraph GND[Ground base station]
        PS[External power supply] --> PP[Power supply and protection]
        DC[Data collection and processing] <--> ODI[Optical data interface]
    end
    subgraph TETHER[Hybrid tether: power + optical fibre]
    end
    subgraph UAS[Airborne platform - GeoDrone X4L]
        OD[Optical data interface] <--> RT[Onboard data interface / router]
        RT --> LORA[LoRa radio subsystem]
        RT --> G5[5G radio subsystem]
        PC[Power conversion and distribution] --> FP[Flight and propulsion systems]
    end
    PP -- Electrical power --> PC
    ODI <-- Bidirectional data --> OD
    LORA -. wireless .-> FV[Forestry vehicles and field devices]
    G5 -. wireless .-> FV
```

## 3 Materials and Methods

This section describes the approach used to convert the GeoDrone X4L into a tether-powered aerial LoRa/5G base station. The project follows a design and test approach. This means we research, design and test individual subsystems before integrating them into the complete system.

First, the existing UAS is assessed to identify reusable components and required modifications. Next, suitable LoRa/5G communication modules, tether power equipment and data link components are selected and integrated. Then a base station is built to house the power and data modules. Finally, the individual subsystems and complete prototype are tested to evaluate communication coverage, ease of use, remote controller reliability, deployment time, and performance under Arctic conditions.

The materials, tools, software, and methods used during each phase are described in the following subsections.

### 3.1 Research Methods

For component selection, a simple ranking approach is used during the research phase. Components are evaluated based on delivery time, since the project has a limited duration of 14 weeks. This is especially important because special cables and connectors must be ordered from organisations outside Finland. Technical suitability, such as voltage level, current rating, communication interface, weight, and operating temperature, is checked before a component is selected. If multiple suitable options are available, preference is given to components suitable for Arctic conditions that still meet the basic requirements. Finally, simpler solutions are preferred over more complex ones, as they are easier to implement and debug within the limited project timeframe.

#### 3.1.1 UAS assessment and upcycling

To determine which components of the GeoDrone X4L can be reused, the UAS was inspected. The existing hardware and wiring were documented. The manual was used to identify system details, such as the power input and possible component modifications.

Testing whether the existing motors, electronic speed controllers, sensors, lights, and other electronics can be upcycled is important to make the final project operational. Some of these components may no longer work because of the crash.

Finally, the original flight controller was compared with open-source alternatives based on hardware compatibility, available documentation, and suitability for the intended communication system. The selected flight controller was documented so it can be replaced in the future if needed.

#### 3.1.2 LoRa/5G communication solution selection

Since the payload is outside the scope of this project, the communication research is limited to the LoRa and 5G modules. The project investigates which connections are needed to integrate these modules into the UAS. It also determines how much power the modules need, so the drone can be prepared for future use.

The selected LoRa and 5G modules were documented, including their electrical connections, power requirements, and possible placement on the UAS.

#### 3.1.3 Tethered power and data-link development

Several factors were considered when researching the tether cable. The most important factor was whether the cable can handle Arctic temperatures. The power-delivery method was also investigated. A cable with the lowest possible cross-sectional area was selected to keep the weight as low as possible. This is important because a UAS cannot carry much extra weight.

Fiber optic and Ethernet were compared for the data link. Fiber optic was selected because it offers lower weight and higher speed. The main disadvantage is the more complex connection process.

Because the ground station is placed in the snow, a waterproof enclosure was selected to protect the important components. The ground station converts 230 V AC power into a usable DC supply for the UAS. It also includes an easy-to-use connection for the fiber-optic cable, making the system neat and simple to set up.

#### 3.1.4 System integration

The selected subsystems were integrated step by step into the UAS. The power-distribution system, optical data link, and LoRa/5G connection points were configured and tested individually before being combined into the complete prototype.

This incremental approach allowed each subsystem to be verified before testing the full system. It reduces the risk of hardware failures or configuration issues.

#### 3.1.5 Testing and validation

The complete system was tested to answer the research questions. The remote-controller link was tested with the 5G module powered on and off to determine its influence on the connection.

LoRa/5G coverage was measured at different distances, heights, and locations. The deployment process and ease of use for research groups were also tested. The power system and the reliability of the optical connection were tested as well.

Because Arctic conditions are important, the components were tested in a special climate chamber at Lapin AMK. During these tests, data were collected on the tether, LoRa/5G modules, signal strength, latency, range, voltage, current, temperature, and connection stability.

### 3.2 Source Selection

This section explains which sources and data were collected, how they were found, and why they are useful for the project. It also explains which sources were selected and which were not suitable for this project.

#### 3.2.1 Technical Documentation

Technical documentation was collected to understand the existing GeoDrone X4L and select suitable components. The GeoDrone X4L manual was translated because the original documentation was in Finnish. This document provided important information about the power input and startup procedures.

Datasheets and user manuals were researched because most components are DJI components, and documentation for these components is available. Datasheets and user manuals for the LoRa and 5G modules, power converters, tether cable, and optical-fiber equipment were also collected.

These sources were used to check voltage levels, current requirements, communication interfaces, connector types, and operating temperatures. Sources that matched the project requirements were implemented in the final design.

#### 3.2.2 Workplace Information

Information about the GeoDrone X4L was collected through Lapin AMK. This included details about the crash, damaged mapping equipment, available spare parts, and the intended use of the UAS in future projects. This information was used to decide which components could be upcycled and which had to be replaced.

Information about the existing mobile communication trailer was also collected. The trailer provides 5G communication, but its antenna remains below the trees and provides limited coverage in forested areas. This information helped define the communication problem and the need for an aerial LoRa/5G base station.

#### 3.2.3 Online Research

Online sources were collected using search engines, manufacturer websites, GitHub repositories, and documentation from open-source tethered UAS projects. These sources were used to compare flight controllers, tether cables, power converters, and optical-fiber solutions.

Sources were selected based on relevance, technical detail, reliability, availability, and compatibility with the GeoDrone X4L. Sources that did not match the project requirements, such as solutions with excessive weight, unsuitable voltage levels, or poor documentation, were not implemented.

#### 3.2.4 Test Data

Test data were collected during subsystem and full-system testing. The collected data include signal strength, latency, range, voltage, current, temperature, deployment time, and connection stability.

The remote-controller link was tested with the 5G module powered on and off. LoRa/5G coverage was measured at different distances, heights, and locations. The tethered power system and optical data link were also tested to record voltage, current, and connection stability.

Where possible, components were tested in a climate chamber at Lapin AMK to evaluate their performance under Arctic conditions.
