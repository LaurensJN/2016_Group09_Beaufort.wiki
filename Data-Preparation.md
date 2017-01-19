The beaufort plugin uses different data sets as input for defining the importance of each obstruction. Within the city of Rotterdam we have some data layers that are fixed/static, being the layer of important buildings, the road network and the background map of Rotterdam. There is also dynamic data, including the layer with roadblocks and the layer with firetrucks. This is a summary of the data model:


![](https://github.com/LaurensJN/2016_Group09_Beaufort/blob/master/Images/UML_final.jpeg)


##Input

####Fixed layers
* Map of Rotterdam grey 
* Layer hospitals + buffer
* Layer firebrigades + buffer
* Layer police stations + buffer
* Roads
    + Attribute: Importance (Small, medium, large)  
  
Besides layers that are fixed and set for each city, we have data that is provided by the dispatch. Citizens can make a call or write on social media to the dispatch to pass on a certain obstruction. Extra information will be added as an attribute. 

####Input from Dispatch (real time) (= OUTPUT FOR APP)  
* Layer with roadblocks:
    + Attribute: Location
    + Attribute: Completely blocked/partly blocked (+50/+0 Importance)
    + Attribute: Notes (is it a tree, street light, something else) 

## Importance
To define the importance of each obstruction we sum up all the values of all aspects taken into account. The various values are mentioned as numbers. ([Flowchart](https://github.com/LaurensJN/2016_Group09_Beaufort/wiki/Use-Case-and-User-Requirements#flowchart))

Once all that information is taken into acount to make the importance list , the real time location of each car is needed.
####Generated input (real time) (= OUTPUT FOR PLUGIN)
* Layer with cars
    + Attribute: Team in car

* Layer with car to all roadblocks
    + Attribute: All distances of selected car to incidents
This layer is only a temporary layer: it is deleted before the end of the calculation. 

* Layer route car to roadblock
    + Attribute: Total importance
    + Attribute: Length importance
    + Attribute: Road importance
    + Attribute: Totally/Half blocked
    + Attribute: Near important building (Bool)

The fixed layer information we have defined as the following: 
**Importance road based on building:**  
* 100 if road in a 200 meter buffer of an important building (Ambulance entrances, firestations, policebase)  
* 0 if not.  
![](https://github.com/LaurensJN/2016_Group09_Beaufort/blob/master/Images/import%20building.PNG)

**Importance road based on road type&building:**  
**roads divided by type:**  
- Ringroad (red, importance + 250)
- Distribution road(yellow, importance + 150)
- General Road (green, importance + 50)

![types of roads ](https://github.com/LaurensJN/2016_Group09_Beaufort/blob/master/Images/road%20importance.PNG)

**Importance distance**

Importance roadblock based on distance to firetruck:  
Importance = 500-(dist/maxdist)*500  
where dist = distance from truck to incident x  
and maxdist = distance from truck to furthest incident at that moment  

[Next Page: Visualisation](https://github.com/LaurensJN/2016_Group09_Beaufort/wiki/Visualisation)  
[back to home](https://github.com/LaurensJN/2016_Group09_Beaufort/wiki)
