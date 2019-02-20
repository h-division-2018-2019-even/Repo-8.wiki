**Assignment of weightage for the stated objectives**

|Slno.|Objectives|Weightage|
|:-----|:----------|:-----------|
|01|Interactive.|9|
|02|User-friendly.|5|
|03|Portable.|3|
|04|Rugged in nature.|4|
|05|Semi-automatic.|2|

**PUGH CHART**

|Slno.|Objectives|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|:-----|:----------|:-----------|:-----------|:-----------|:-----------|:-----------|
|01|Interactive.|9|Datum|0|0|0|
|02|User-friendly.|5|Datum|0|0|0|
|03|Portable.|3|Datum|0|0|+|
|04|Rugged in nature.|4|Datum|+|-|++|
|05|Semi-automatic.|2|Datum|+|+|--|
|+Score|||0|6|2|11|
|-Score|||0||0|-4|4|
|Total|||0|6|2|7|

**Justification of PUGH chart**

|Design Idea No.|Objective|Score given|Justification|
|:--|:----------|:-----------|:-----------|
|1|Interactive.|0|Datum|
||User-friendly.|0|Datum|
||Portable.|0|Datum|
||Rugged in nature.|0|Datum|
||Semi-automatic.|0|Datum|\
|2|Interactive.|0|As interactive as Datum|
||User-friendly.|0|As user-friendly as Datum|
||Portable.|0|As portable as Datum|
||Rugged in nature.|4|More rugged and stronger than Datum|
||Semi-automatic.|2|More automated than datum|\
|3|Interactive.|0|As interactive as Datum|
||User-friendly.|0|As user-friendly as Datum|
||Portable.|0|As portable as Datum|
||Rugged in nature.|-4|Less rugged and weaker than datum|
||Semi-automatic.|2|More automated than Datum|\
|4|Interactive.|0|As interactive as Datum|
||User-friendly.|0|As user friendly as Datum|
||Portable.|3|More portable than Datum|
||Rugged in nature.|8|Much stronger and rugged than Datum|
||Semi-automatic.|-4|Much less automated than Datum|

## Selected Design

![img_20190217_214132](https://user-images.githubusercontent.com/46989137/52915779-047e9f80-32fe-11e9-88a5-c801ea2f36b3.jpg)


## Clustering of sub-functions 

![subsystems](https://user-images.githubusercontent.com/46989137/53117156-49aa0800-3570-11e9-92a6-46440a397788.PNG)


# Identified list of subsystems

1.User authentication-1\
2.Seed Processing\
3.Detection of Obstacles\
4.User authentication-2

### Functional tree and Component Hierarchy


<img width="4000" alt="functiontree2" src="https://user-images.githubusercontent.com/46989137/52731066-da1da100-2fe2-11e9-9ec4-9760203c2586.PNG">

### Component Hierarchy 


![component h](https://user-images.githubusercontent.com/46989137/53120153-33537a80-3577-11e9-8465-0ba47044253e.PNG)

### System Interaction details table

|              |Sub System 1|         |
|-------------|--------|------------|
|             |Sub System 2|Sub System 3|Sub System 4|
|Energy Interaction|Yes|Yes|yes|
|Data Interaction|Yes|No|Yes|
|Material Interaction|No|No|No|
|spatial Interaction|Yes|Yes|Yes|

|              |Sub System 2|         |
|-------------|--------|------------|
|             |Sub System 1|Sub System 3|Sub System 4|
|Energy Interaction|No|Yes|yes|
|Data Interaction|Yes|Yes|No|
|Material Interaction|No|No|No|
|spatial Interaction|No|Yes|No|


|              |Sub System 3|         |
|-------------|--------|------------|
|             |Sub System 1|Sub System 2|Sub System 4|
|Energy Interaction|Yes|Yes|yes|
|Data Interaction|Yes|Yes|No|
|Material Interaction|No|No|No|
|spatial Interaction|Yes|Yes|Yes|


|              |Sub System 4|         |
|-------------|--------|------------|
|             |Sub System 1|Sub System 2|Sub System 3|
|Energy Interaction|Yes|Yes|yes|
|Data Interaction|No|Yes|No|
|Material Interaction|No|No|No|
|spatial Interaction|Yes|Yes|Yes|

