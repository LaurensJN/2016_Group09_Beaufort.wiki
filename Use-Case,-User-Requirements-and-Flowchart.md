# Use Case
During a severe storm (GRIP 2), chaos has broken out throughout Rotterdam. There is a lot of damage on houses, cars and trees. The emergency response services, such as the fire brigade, police and ambulances, need to have a clear path through the city to help citizens as fast as possible. The SDSS _"Beaufort"_ assists in tackling this problem. In what order and how to solve the incidents which are blocking roads?

Jean-Paul Jansen is a firefighter in the region of Rotterdam. A huge storm has just struck Rotterdam and lots of incidents have been reported to the dispatch about fallen trees and other objects that block roads. The dispatch has sent out instructions to all the vehicles on where they have to go. It is unclear what kind of prioritising system they use for this, so it can occur that minor incidents are solved before major ones, or that a firetruck has to go to the other side of a city to solve a major incident, because closer trucks are already occupied. 

The vehicle of Jean-Paul has gotten instructions on where to go to, and what tools to take, but on their way to the incident, their vehicle comes upon a blocked road, which has to be cleared in order to pass. In retrorespect it appears that the dispatch already had a report of this roadblock, but the navigation system did not known this beforehand. This irritates Jean-Paul, because it cost a lot extra time to reach the more important incident. 

It is also unclear how the dispatch decides which incidents are more important to solve. Jean-Paul thinks there should be a systematic approach to this, maybe a system that shows all the incidents and roadblocks in Rotterdam and calculates the incident with the highest priority for a certain vehicle, so that there would be less delay for the citizens and all the incidents could be solved in a more efficient way. 

Jean-Paul thinks that there are several points to be taken into account:
* Which blockage has the most priority to be solved for a certain firefighter, taking into account the distance to the blockage and the importance of a certain road?
* What is the shortest path to this incident, without having to travel on blocked roads?
* How can different fire brigade stations work together to solve the problems in the city as soon as possible?

# User Requirements
The following points are required of the SDSS:
* The system can prioritise different blockages, based on the location of the incident:  
    * What type of road is it blocking (main/medium/small)  
    * Is the road important for access to an important building (hospital/firestation/policestation)?  
    * Is it fully or partially blocking the road?  
    * What is the distance from the firefighter to the blockage?  
* The system takes as an input the reported blockages by civilians via the emergency centre. The dispatch uses the SDSS to mark the accidents and label them on specifications such as if the road is fully or partially blocked, and what kind of object blocks the road.  
* The system shows the shortest route to the blockage which the firefighter has to tackle, taking into account the roads blocked by other incidents.
* The system has an additional feature which gives the firefighters the possibility to call in for extra help if they don't have the right equipment or manpower to solve the incident.
* The system can produce a report of who has solved which incident, with a starting time of when the incident was reported and an ending time of when the firefighter solved it. 
* The SDSS should be minimalistic, fast and easy to use. The firefighter should have to click as few buttons as possible to get what he needs to know, without having to read a lot of text or set a lot of options. 
* The SDSS should be clear in how it determines where a firefighter should go, so that they know why they are going somewhere. This helps in the user experience and clarity of the system. There should be a feedback possibility where they can get insight into the importance rating system. 

We explicitly chose not to give the firefighters the option where to go to, but only to explain why they are going somewhere, because in crisis management, emergency forces usually don't have enough time to evaluate all the options and then decide on where they are going. They just get assigned a task. There should be an option in the SDSS for the dispatch to manually override the choices of Beaufort. 
#Flowchart  
![](https://github.com/LaurensJN/2016_Group09_Beaufort/blob/master/Images/Flowchart%202%20.png)

[Next Page: Data Preparation](https://github.com/LaurensJN/2016_Group09_Beaufort/wiki/Data-Preparation)  
[back to home](https://github.com/LaurensJN/2016_Group09_Beaufort/wiki)
# activity diagram
![](https://github.com/LaurensJN/2016_Group09_Beaufort/blob/master/Images/Activity%20diagram.png)
