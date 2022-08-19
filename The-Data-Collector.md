<img src="https://user-images.githubusercontent.com/24510934/185641756-818a7be1-2e4d-4782-996a-251ea0288f41.png" alt="The Normal Distribution representation" width="400" align="right" /> 

# Description
The Data Collector is a the asset that will save the observations of our parameter of choice and calculate the player's performance regarding that aspect of gameplay.

It works by saving at every fraction of time a snapshot of the data inside a List. This list then is used to calculate the normal distribution of the variable and the zScore(Standard score) of the mode (The latest observation). This list is saved in a JSON file to maintain the same level of assessment between play sessions.

# How to use
<img src="https://user-images.githubusercontent.com/24510934/185645733-2b4128b0-204c-45d3-a04d-ca5afbd343eb.png" alt="The Normal Distribution representation" width="400" align="right" /> 

In order to use the Data collector, you need to insert it to your Asset that you want to assess. Then, in the code of the class that you want to observe, you have to include a `DataCollector` object. Then, in your `Update` function, you will need to assign the variable to observe to the parameter `DataCollector.valueToSave`.
After that, you will need to check and modify the parameters of the Data Collector Object in order to fulfil you needs:

### Data
The Data variable is a readonly variable showcasing the observations that have been inserted in the list. You can open it to see if the observations are being registered properly.

### valueToSave
This is a preview of the variable being saved by the Data Collector.

### fileName
This is going to be the name of the `JSON` file our observations will be saved to. When the Data Collector is activated, it will look for a `DDASaveFolder` directory, and save the `JSON` file to that directory. Note that if the Data collector can't Find the `DDASaveFolder` directory, it will create one automatically.


