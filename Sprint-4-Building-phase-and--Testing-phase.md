# Subsystem: watering

## Fabrication Plan
|Part|Off-the shelf part/custom-made or hand crafted part|Type of material|Fabrication process needed|Approximate time needed for fabrication|
|----|------------------------------|------------------|-----------------------------|----------------|
|1|PVC pipe|Polyvinyl chloride|Cutting it as per required measurment|1 hour|
|2|PVC caps|Polyvinyl chloride|-|-|
|3|3 Aluminium patti|Aluminium|Cutting and drilling(for holes)|3 hours|
|4|U clamp|steel|-|-|
|5|1 DC motor(10 rpm)|-|-|-|
|6|1 relay|-|-|-|


## Interaction aspect details after building

Comparison with subsystem 1

||subsystem 2|subsystem 3|subsystem 4|
|-----------------|--------------|--------------|---------------------|
|Energy interaction|No|No|No|
|Data interaction|No|Yes|No|
|Material interaction|No|No|No|
|spacial interaction|No|No|No|

# coding

  else if(data=='3')

   {

      digitalWrite(2,HIGH);

      digitalWrite(3,LOW);

   }

   else if(data=='4')

   {

      digitalWrite(2,LOW);

      digitalWrite(3,HIGH);

   }

   else if(data=='5')

   {

      digitalWrite(2,LOW);

      digitalWrite(3,LOW);

   }

## subsystem - Watering


![IMG-20190421-WA0020](https://user-images.githubusercontent.com/46991503/56474024-21b42380-6491-11e9-9394-2654288fc585.jpg)

## Functionality test plan

||Planned inputs for the function|Test procedure for checking function|Excepted output|Actual outputs after testing|pass/fail|
|--|----------------------|------------------------|----------------------|----------------------|----------|
|1|Power|directly connecting to the adapter|Rotation|Rotation|pass|
|2|power|After relay and aurdino connections, checking using adapter|Rotation|Rotation|pass|
|3|power|Checking using blutooth model|Half Rotation clockwise and Half Rotation anticlockwise|-|fail|
|4|power|Checking using blutooth model|Half Rotation clockwise and Half Rotation anticlockwise|Half Rotation clockwise and Half Rotation anticlockwise|pass|


