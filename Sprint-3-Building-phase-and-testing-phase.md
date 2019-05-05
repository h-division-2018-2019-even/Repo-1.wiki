# Subsystem: Seed sowing

## Fabrication Plan

|Part|Off-the shelf part/custom-made or hand crafted part|Type of material|Fabrication process needed|Approximate time needed for fabrication|
|----|------------------------------|------------------|-----------------------------|----------------|
|1|Foam sheet||cutting and making it as circle|4 hours|
|2|1 DC motor|-|-|-|
|3|chassy|steel|making hole required for sowing|1 hour|
|4|Funnel|plastic|-|-|
|5|1 relay|-|-|-|

## Interaction aspect details after building

Comparison with subsystem 3

||subsystem 1|subsystem 2|subsystem 4|
|-----------------|--------------|--------------|---------------------|
|Energy interaction|No|No|No|
|Data interaction|No|Yes|No|
|Material interaction|No|No|No|
|spacial interaction|No|No|No|

# coding

 else if(data=='1')

   {

      digitalWrite(12,LOW);

   }

   else if(data=='2')

   {

      digitalWrite(12,HIGH);

   }


## sub-system 3-seed sowing

### storage


![IMG-20190421-WA0019](https://user-images.githubusercontent.com/46991503/56473994-af434380-6490-11e9-8b56-a047bbe1e92c.jpg)

### Mechanism

![IMG-20190421-WA0023](https://user-images.githubusercontent.com/46991503/56474010-f7fafc80-6490-11e9-8bcf-d5dbbc514f38.jpg)

## Functionality test plan

||Planned inputs for the function|Test procedure for checking function|Excepted output|Actual outputs after testing|pass/fail|
|--|----------------------|------------------------|----------------------|----------------------|----------|
|1|Power|directly connecting to the adapter|Rotation|Rotation|pass|
|2|power|After relay and aurdino connections, checking using adapter|Rotation|Rotation|pass|
|3|power|Checking using blutooth model|Rotation|-|fail|
|4|power|Checking using blutooth model|Rotation|Rotation|pass|


