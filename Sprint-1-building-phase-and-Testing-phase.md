# Subsystems: Movement and digging

## Fabrication Plan

|Part|Off-the shelf part/custom-made or hand crafted part|Type of material|Fabrication process needed|Approximate time needed for fabrication|
|----|------------------------------|------------------|-----------------------------|----------------|
|1| chassy |steel|Bended at edges|2 hours|
|2|wheels|-|-|-|
|3|Motor clamps|steel|-|-|
|4|2 L-clamps|steel|bending|1 hour|
|5|2 DC motor(60 rpm)|-|-|-|
|6|2 Relays|-|-|-|

  * This sub-system will consist of the 4 wheels connected to the base, two of which will be clamped, with to 60-rpm dc 
   motors, to the rear of the base to allow for movement. The other two will be connected to pseudo shafts clamped to the 
   front of the base. The motors will be connected to dual channel relays connected to the arduino and powered by battery. 


## Interaction aspect details after building

Comparison with subsystem 1

||subsystem 2|subsystem 3|subsystem 4|
|-----------------|--------------|--------------|---------------------|
|Energy interaction|No|No|No|
|Data interaction|No|Yes|No|
|Material interaction|No|No|No|
|spacial interaction|No|No|No|

Explanation:
* No Energy interaction between movement and Digging unit and sowing unit,Digging unit and Soil covering unit, Digging unit and Watering unit.
* There should be some data interaction between all subsystems, means if one subsystem dose not work, next subsystem should stop working, even though there is no data interaction between some subsystems, there are connected if first subsystem does not automatically following  subsystems stops working.  
* No Material Interaction between  movement and Digging unit and sowing unit,Digging unit and Soil covering unit, Digging unit and Watering unit.
* No Spatial Interaction between  movement and Digging unit and sowing unit,movement and Digging unit and Soil covering unit, movement and Digging unit and Watering unit.

# coding

## Forward

  if(data=='0')

   {

      digitalWrite(9,HIGH);

      digitalWrite(10,LOW);

      digitalWrite(5,HIGH);

      digitalWrite(6,LOW);

   }

## Backward

 else if(data=='6')

   {

    digitalWrite(9,LOW);

    digitalWrite(10,HIGH);

    digitalWrite(5,LOW);

    digitalWrite(6,HIGH);

  }

## Right and left

else if(data=='7')

   {

    digitalWrite(9,HIGH);

    digitalWrite(10,LOW);

    digitalWrite(5,HIGH);

    digitalWrite(6,HIGH);

   }

   else if(data=='8')

   {

    digitalWrite(9,HIGH);

    digitalWrite(10,HIGH);

    digitalWrite(5,HIGH);

    digitalWrite(6,LOW);

   }

## stop

 else if(data=='9')

   {

    digitalWrite(9,HIGH);

    digitalWrite(10,HIGH);

    digitalWrite(5,HIGH);

    digitalWrite(6,HIGH);

   }

# Subsystem 1-movement and digging

## Movement

![IMG-20190421-WA0022](https://user-images.githubusercontent.com/46991503/56473964-6e4b2f00-6490-11e9-92dd-3d4078150fe7.jpg)

## Digging

![IMG-20190425-WA0022](https://user-images.githubusercontent.com/46991637/56715260-cade7080-6754-11e9-94e2-a44c5091784f.jpg)


## Functionality test plan

||Planned inputs for the function|Test procedure for checking function|Expected output for the function|Actual outputs after testing|pass/fail|
|--|------------------------|----------------------|-----------------------|-------------------------|----------|
|1|Power|directly connecting to the adapter|Movement|Movement|pass|
|2|power|After relay and aurdino connections, checking using adapter|Movement|Movement|pass|
|3|power|Checking using blutooth model|Movement|Movement|pass|




 