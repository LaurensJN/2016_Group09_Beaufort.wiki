Open Scenario  
self.openScenarioButton.clicked.connect(self.openScenario) _manual input: which city, loading data_  
***
Select car  
self.selectLayerCombo.activated.connect(self.setSelectedLayer) _automatic input_  
self.selectAttributeCombo.activated.connect(self.setSelectedAttribute) _manual input: car_  
***
shortest route firebrigade vehicles:  
self.shortestRouteButton.clicked.connect(self.calculateRoute) _automatic input: real time importance_  
*** 
Button get shortest route (attribute?) (to not measure it twice)  
?? _manual input: show GPS_  