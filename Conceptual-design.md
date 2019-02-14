## Problem definition by listing the objectives

Design a seed sowing bot which sows the seeds at specific distance and is able to carry by the user. It should be safe(It should not have sharp edges). Cost of the machine should not exceed Rs.4000/- and Weight of the machine should be within 4 kg, It should be able to carry atleast of 300 g of seeds at a time. The bot should carry seeds with it, dig the ground for sowing, should pour five to six seeds at a time. It should be able to cover the seeds with soil after sowing and should notify the user once the seeds get exhausted. It is completely a Automated Machine.

## Inputs and output of the system

|S.N0.|  Inputs  |  output  |
|-----|----------|----------|
|1|Energy|Energy|
|2|Seeds|Dispensing|
|3|Water|Sprinkling|

## Black Box Representation
![](https://user-images.githubusercontent.com/46964727/52769281-dd9e4000-3055-11e9-9f3c-81590c0fc503.png)


## Functions of the system

1. Motion in a straight line
2. Digging
3. Dispersing of seeds
4. Covering the soil after sowing
5. Sprinkling of water

## User interaction

|  User action  |  System Behaviour  |
|---------------|--------------------|
|Indication to start|Machine will start|
|-|Asks for the input|
|Setting the distance|Accepts the input|
|-|Detects the obstacle if there any|
|Controlling the movements|It will move accordingly|
|-|dig the soil|
|-|sow the seeds|
|-|cover the soil|
|-|watering the soil|
|Indication to turn/stop|It will take turn/stop|

## Functional Tree
![](https://user-images.githubusercontent.com/46964727/52769437-4be30280-3056-11e9-9a53-d5d9a0888322.png)

## Glass Box
![](https://user-images.githubusercontent.com/46991637/52779286-cf5c1e00-306d-11e9-9f9f-03e38e32e337.png)



## Morphological chart by exploring the other alternative means of achieving the functions
| Function| Mean 1| Mean 2 | Mean 3 | Mean 4|
|---------|-------|--------|--------|-------|
|Mode of Interaction|Pressing the buttons|Blutooth|-|-|
|Digging|Spade/shovel|Metal claw|Drilling|Excavator|
|Storage system|Funnel|Box|Cylinder like structure|-|
|Dispensing|using wheels|a container with hole|shooter|
|Locomotion|wheels|spider legged|Crwaler|Bipedal walking|
|Obstacle detection|IR sensor|Ultrasonic sensor|Magnetic sensor|Acustic sensor(mechanical waves)|



