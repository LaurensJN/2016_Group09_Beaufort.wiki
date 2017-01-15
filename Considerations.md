* We won't take into account the 'Tree Register'. This is too much data for what it is worth. The dispatch can also ask people about the size of the tree. It is not necessary to have a whole database about this, because the exact location of the tree will probably not be known. 

* The dispatch will also look at input via the twitter feed of the [Fire Brigade Rotterdam](https://twitter.com/112rijnmond). If people send photo's of fallen trees, they will have more information about the incident and what kind of equipment is needed to solve it.  

* The option to save a scenario is not taken into account in the SDSS. For crisis management the tool must be as simple as possible, to save time and make it clear for the user (the fireman), who doesn't have a lot of time to look at all the options. The fireman only wants to see where he must go. 

* We decided to give the roads within a circle of 200 m of the important buildings more weight. First we wanted to make a 200 m per road, but it does not really matter, mostly because we also make a difference in the size of the roads. 

* the firefighters can select the car they are in. Then the first incident where they have to go is calculated after pressing a button. 

* In the output we want the cars shown on their real time location. However with this version we will not show this, due to the fact that we cannot make people drive around now. 

* The calculation of importance of a roadblock is now calculated by an arbitrary formula consisting of the importance of roads (also based on the nearness of important buildings) and the distance from a truck to a roadblock. This formula could be improved, in order to reach the best solution. 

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

