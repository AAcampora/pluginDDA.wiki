# What is this plugin
This plugin has been created for the purpose to help beginner Unity developers to integrate a simple solution for Dynamic Difficulty Adjustments. 
This plugin will aid the designer by giving them tools to calculate the player's performance and calculate shortfalls of that data. Also it will help with adjusting parameters that the designer deems important for the balance of their game. This plugin requires minimum code implementation, while favoring most of it's setup on the Unity inspector. 

# Dynamic Difficulty Adjustments
<img src="https://i.ytimg.com/vi/xgQhefFOXrM/maxresdefault.jpg" alt="The Normal Distribution representation" width="400" align="right" /> 
The Dynamic Difficulty Adjustment I will be using for the plugin is inspired by the Hamlet System used in Half-Life 2. 
<BR>
The way this system works is by projecting observation of the player data (being Health / items in the inventory/ weapon accuracy) as a Gaussian Distribution, or Normal distribution, and calculating the zScore (Standard score) of the latest observation. 
<BR>Normal Distribution is a probability distribution that shows the near mean are more frequent in occurrence than data far from the mean. This distribution is represented by using a symmetrical bell curve, with the median point at the middle. 
<BR>As you can see, the curve has a great hill near the middle point, and warps and slowly tapers going further away from the median point, representing the less likelihood of data occurring away from the mean. 
<BR>The 2 important parts of a normal distribution that we are going to focus on is the Mean of the data and the Standard deviation. 

* The mean of the data is the average number of all our observations. 

* The standard deviation is the statistic that measures the dispersion of the data along the curve. The higher the deviation of a data point is, the further away from the mean is.

By looking at the standard deviation, we can evaluate if the mode (the latest observation) is positive or negative, and how far from the mean is, which we can use to understand if the player is failing  or outperforming their challenge.
# Why use DDAs 
<img src="https://i.redd.it/bkcq3dbr59u71.png" alt="The Normal Distribution representation" width="300" align="right" /> 
One of the biggest challenges for a designer is the balance of the games challenge. They have to be able to create an environment where the player is challenged: not too much to be frustrating, and not too less to make the player bored. This state is known as the Flow State, a condition where the player becomes fully immersed in the game, and loses the feeling of time passing or using a controller.
<BR>Balancing game experience ultimately can make or break the popularity of a game, especially when it comes to the entry level required for certain titles: Some games might be too difficult at the beginning, discouraging the player from carrying on with the title. This is why some games have implemented DDAs, in order to provide a dynamic experience that adapts to the player's performance, for example: Resident Evil 4 implements DDAs to balance the amount of ammo given to the player, allowing for a fair yet anxiety inducing experience. Half life 2 Changes Enemy spawn location and ammo spawns depending on the players experience. 

# How does this plugin work
This plugin is comprised of 3 Assets:
 
* The Data Collector
* The DDA Manager
* The Dependent 

The Data Collector job is to collect the observation on a parameter that the designer has deemed important for the assessment of the player's skills (current health, ammo, weapon accuracy, item spaces, time taken to complete a task...).
<BR> The DDA Manager job is to take the zScores from the other Data Collectors and assess if the player is either: Underperforming, Nominal or Outperforming expectations. 
<BR> The dependent job is to change parameters depending on what The DDA manager result is. These parameters are the ones that when changed will impact player experience and change the overall feel of the game (being ammo spawned, enemy spawned, health pickups...).
<BR> The way this plugin work is by assigning observer variables to the data collectors, and then when the DDA manager thinks that the player is failing or succeeding, it will change the Dependent variables accordingly.