####INPUT BEFOREHAND
* Map of Rotterdam grey 
* Layer hospitals + buffer
* Layer firebrigades + buffer
* Layer police stations + buffer
* Roads
    + Attribute: Importance  
  
####OUTPUT BEFOREHAND
* Map of Rotterdam
* Route to obstacle from selected firetruck
    + Attribute: Importance (added values)  

####INPUT FROM DISPATCH (real time) (= OUTPUT FOR APP)  
* Layer with incidents:
    + Attribute: Location
    + Attribute: Completely blocked/partly blocked
    + Attribute: Notes  

####GENERATED INPUT (real time) (= OUTPUT FOR APP)
* Layer with cars
    + Attribute: Team in car

* Layer distances
    + Attribute: All distances cars to incidents


# Input in images:

roads divided by type: 
- Ringroad (250)
- Distribution road(150)
- General Road (50)
