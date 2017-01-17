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
* Layer with roadblocks:
    + Attribute: Location
    + Attribute: Completely blocked/partly blocked (+50/+0 Importance)
    + Attribute: Notes  

####GENERATED INPUT (real time) (= OUTPUT FOR APP)
* Layer with cars
    + Attribute: Team in car

* Layer distances
    + Attribute: All distances cars to incidents


# Input in images:  
**roads divided by type:**  
- Ringroad (red, importance + 250)
- Distribution road(yellow, importance + 150)
- General Road (green, importance + 50)

![types of roads ](https://github.com/LaurensJN/2016_Group09_Beaufort/blob/master/Images/road%20importance.PNG)

**roads close to important buildings**  
the roads with a radius of 200 meter around an important building (Ambulance entrances, firestations, policebase) will get an extra importance amount (+ 100) .   
 
![](https://github.com/LaurensJN/2016_Group09_Beaufort/blob/master/Images/import%20building.PNG)