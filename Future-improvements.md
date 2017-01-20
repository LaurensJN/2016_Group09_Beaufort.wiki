If this plugin would be used in real life, there are multiple additions to improve the usability. These are a few suggestions:

* Beaufort would work best with real time data. Firetrucks can be positioned with GPS, so their actual location could be tracked. Also the dispatch should have the possibility to add new roadblocks that are reported by citizens. 
* The algorithm of importance could need some finetuning. We now used arbitrary importance values for the different parts, but this could be improved by someone who has more experience with road blockages. 
* Unfortunately we didn't manage to add the feature of routes not going through blocked roads; this was difficult to implement, because when you exclude roads with obstacles, the obstacle that is chosen can't be reached either.
* There is also the possibility to include more than only roadblocks. During a storm, other disaster scenarios could also happen such as a flood or power outages. These kind of incidents could be added and given a certain importance too. 
* The route is now calculated using Dijkstra's shortest distance. It would be better to calculate it using a shortest time algorithm, taking into account the maximum speed that can be driven on a certain road. This would make sure that the firefighter is travelling the fastest route. 

[back to home](https://github.com/LaurensJN/2016_Group09_Beaufort/wiki)