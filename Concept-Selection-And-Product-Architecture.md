## Weights Assigned to prioritized objectives

|Sl.No|Objectives| Weightage|
|-----|----------|----------|
|1.|Portable|8|
|2.|Safety|6|
|3.|Sowing|5|
|4.|User friendly|4|

## PUGH Chart

|Objectives| Weigtage|Design Idea 1|Design Idea 2| Design Idea 3| Design Idea 4|    
|----------|----------|-------------|-------------|--------------|--------------|
|Portable|8|D|+|-|0|
|Safety|6|D|+|--|0|
|Sowing|5|D|++|0|-|
|User friendly|4|D|+|--|-|
|Total|23|0|28|-28|-9|

## The Best Concept selected is Design Idea 2

## Justifications:
|Design Idea No.|Objective|Score given|Justification|
|---------------|---------|-----------|-------------|
|1|Portable|Datum|-|
||Safety|Datum|-|
||Sowing|Datum|-|
||User friendly|Datum|-|
|2|Portable|8|Easily portable because of less weight|
||Safety|6|Saftey enough as we used proper materials in proper way|
||Sowing|10|Efficiently sows the seeds|
||User friendly|4|As it contains all the requirements needed by client|
|3|Portable|8|Can be portable, as it is big  its not that easy|
||Safety|6|Not that safe because soil driller is used|
||Sowing|5|Do not have mechanism for sowing|
||User friendly|4|It have drawbacks, so not user friendly|
|4|Portable|8|Can be portable but not that easy|
||Safety|6|May harm during process, not sure|
||Sowing|5|It sow the seeds but not in bunk, but one by one|
||User friendly|4|As it is not that efficient enough to work, it is not user friend|

## Selected Design
![](https://user-images.githubusercontent.com/46964727/53509707-60a5a880-3ae2-11e9-8361-48e256947aeb.jpg)
## Clustering of functions and sub-functions into subsystems in glass-box:

![](https://user-images.githubusercontent.com/46964727/53140618-53089400-35b3-11e9-8f03-b83e2daafa11.png)

## Identified Sub Systems list:

|Subsystem no.|Subsystem Name|
|-------------|----------------|
|1|Digging unit|
|2|Sowing unit|
|3|Soil covering unit|
|4|Watering unit|

## Functional Tree:
![](https://user-images.githubusercontent.com/46964727/53140699-96630280-35b3-11e9-899d-155a9797d45a.png)

## Component Hierarchy:
 ![](https://user-images.githubusercontent.com/46964727/53143754-6b7eab80-35bf-11e9-883b-e1c0f9d8fffa.png)

## Interaction Details:

## Comparision with subsystem movement and Digging unit(1)                                      |
|               |sowing unit(2)|Soil covering unit(3)|Watering unit(4)|
|---------------|--------------|---------------------|----------------|
|Energy Interaction|0|0|0|
|Data Interaction|1|1|1|
|Material Interaction|0|0|0|
|Spatial Interaction|0|0|0|

Explanation:
* No Energy interaction between movement and Digging unit and sowing unit,Digging unit and Soil covering unit, Digging unit and Watering unit.
* There should be some data interaction between all subsystems, means if one subsystem dose not work, next subsystem should stop working.
* No Material Interaction between  movement and Digging unit and sowing unit,Digging unit and Soil covering unit, Digging unit and Watering unit.
* No Spatial Interaction between  movement and Digging unit and sowing unit,movement and Digging unit and Soil covering unit, movement and Digging unit and Watering unit.

# Comparision with subsystem Sowing unit(2)                                             
|                  |movement and Digging unit(1)|Soil covering unit(3)|Watering unit(4)|
|------------------|---------------|---------------------|----------------|   
|Energy Interaction|0|0|0|
|Data Interaction|1|1|1|
|Material Interaction|0|0|0|
|Spatial Interaction|0|0|0|

Explanation:
*No Energy interaction between sowing unit and movement and Digging unit, sowing unit and Soil covering unit, sowing unit and Watering unit.
*There should be some data interaction between all subsystems, means if one subsystem dose not work, next subsystem should stop working.
*No Material Interaction between sowing unit and movement and Digging unit, sowing unit and Soil covering unit, sowing unit and Watering unit. 
**No Material Interaction between sowing unit and movement and Digging unit, sowing unit and Soil covering unit, sowing unit and Watering unit. 

# Comparision with subsystem Soil covering unit(3)                            
|                  |movement and Digging unit(1)|Sowing unit(2)|Watering unit(4)|
|------------------|---------------|--------------|----------------|  
|Energy Interaction|0|0|0|
|Data Interaction|1|1|1|
|Material Interaction|0|0|0|
|Spatial Interaction|0|0|0|

Explanation:
*No Energy interaction between Soil covering unit and movement and Digging unit, Soil covering unit and sowing unit, Soil covering unit and Watering unit.
*There should be some data interaction between all subsystems, means if one subsystem dose not work, next subsystem should stop working.
*No Material Interaction between Soil covering unit and movement and Digging unit, Soil covering unit and sowing unit, Soil covering unit and Watering unit.
*No Material Interaction between Soil covering unit and movement and Digging unit, Soil covering unit and sowing unit, Soil covering unit and Watering unit.

 ## Comparision with subsystem Watering unit(4)                                             
|                  |Digging unit(1)|Sowing unit(2)|Soil covering unit(3)| 
|------------------|---------------|--------------|---------------------|   
|Energy Interaction|0|0|0|
|Data Interaction|1|1|1|
|Material Interaction|0|0|0|
|Spatial Interaction|0|0|0|

Explanation:
*No Energy interaction between Watering unit and movement and Digging unit,Watering unit and sowing unit, Watering unit and Soil covering unit and sowing unit.
*There should be some data interaction between all subsystems, means if one subsystem dose not work, next subsystem should stop working.
*No Material Interaction between  Watering unit and movement and Digging unit,Watering unit and sowing unit, Watering unit and Soil covering unit and sowing unit.
*No Material Interaction between  Watering unit and movement and Digging unit,Watering unit and sowing unit, Watering unit and Soil covering unit and sowing unit.
