####INPUT BEFOREHAND
* Map of Rotterdam
* Layer hospitals + buffer
* Layer firebrigades + buffer
* Layer police stations + buffer
* Roads
    + Attribute: Importance  
  
####OUTPUT BEFOREHAND
* Map of Rotterdam
* Roads
    + Attribute: Importance (added values)  

####INPUT FROM DISPATCH (real time) (= OUTPUT FOR APP)  
* Layer with incidents:
    + Attribute: Location
    + Attribute: Completely blocked/partly blocked
    + Attribute: Size of tree
    + Attribute: Which car is needed
    + Attribute: Tools
    + Attribute: Notes  

####GENERATED INPUT (real time) (= OUTPUT FOR APP)
* Layer with cars
    + Attribute: Own/other car
    + Attribute: Kind of car

* Layer distances
    + Attribute: All distances cars to incidents
