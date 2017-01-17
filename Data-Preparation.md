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

**Importance road based on building:**  
100 if road in buffer of an important building
0 if not. 

**Importance road based on road type&building:**  
case when  "wegbehsrt" is 'G' then  "impor_buil"+ 50  
when "wegbehsrt" is 'V' then "impor_buil"+ 150  
when "wegbehsrt" is 'R' then "impor_buil"+ 250  
end

**Importance roadblock based on distance to firetruck:**  
Importance = 500-(dist/maxdist)*500  
where dist = distance from truck to incident x  
and maxdist = distance from truck to furthest incident at that moment  

# Input in images:  
**roads divided by type:**  
- Ringroad (red, importance + 250)
- Distribution road(yellow, importance + 150)
- General Road (green, importance + 50)

![types of roads ](https://github.com/LaurensJN/2016_Group09_Beaufort/blob/master/Images/road%20importance.PNG)

**roads close to important buildings**  
the roads with a radius of 200 meter around an important building (Ambulance entrances, firestations, policebase) will get an extra importance amount (+ 100) .   
 
![](https://github.com/LaurensJN/2016_Group09_Beaufort/blob/master/Images/import%20building.PNG)