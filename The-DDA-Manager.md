# The DDA Manager
<img src="https://user-images.githubusercontent.com/24510934/186152029-a249f75f-31eb-4bca-80ac-a6d5967cca9f.png" height="200" width="400" align="right" /> 

## Description 

The DDA Manager's job is to take the result from all the Data Collectors and decide if the player is failing or Outperforming. It works by reading the `Current Assessment` status in the `Data Collector` Assets, then counting how many are returning `Underperforming` or `Outperforming`, then it will either trigger the Event `PlayerFailing` or the Event `PlayerSucceding`. 

<BR>

## The Events

### PlayerFaling
`Playerfailing` triggers all the Dependents to decrease or increase a value when the `DDA Manager` believes the player is failing.

### PlayerSucceding 
`PlayerSucceding` triggers all the Dependents to decrease or increase a value when the `DDA Manager` believes the player is Outperforming the challenge.

<BR>

## How to Use

In order to use the `DDA Manager` you need to attach it to a `gameObject` in the scene and then add all the `DataCollector` objects to the `observers` section.


### Observers
here you can insert all the `DataCollector` objects that you want to use in order to make the assessment. Note that you need to declare the size of the `Observers` list in order to make it work properly.

### Failing
This is the counter that counts how many `DataCollector` are returning `Underperforming`. If half + 1 of the `DataCollector` objects are returning `Underperforming`, it will trigger the `PlayerFailing` Event.

### Failing
This is the counter that counts how many `DataCollector` are returning `Outperforming`. If half + 1 of the `DataCollector` objects are returning `Outperforming`, it will trigger the `PlayerSucceding` Event.
