# top_youtubers_analysis
Analyzing data about the top 1000 current youtubers using python and jupyter lab .

## Questions
1. Which country has the most subscribed channels? Does this hold up after scaling for total country populations?
2. Which channels have the most views? Is there a clear correlation between subscribers and views, or do people subscribe but not watch certain channels?
3. What is the relationship between number of videos published and subscriber count? Do channels that publish more often have more subscribers?

## Findings

1. The United States and India have the most subscribers by far, although this does not hold up after scaling. The highest subscribed country per capita is the United Arab Emerates, followed by Puerto Rico and the United States of America. Notably, India drops down to 25th.
2. Channels with more subscribers typically have more views. However, the vast majority of viewers are not subscribed to the channel that they are watching. Also, something of interest is that Mr. Beast has the most subscribers but one of the lowest total views. However this is likely due to him having far less videos.
3. There does not seem to be a relationship between subscribers and the number of videos published by a channel.We receive similar results with regards to the rate of videos being published. Also, I would like to point out that TV9 Bharatvarsh (a Hindu news channel) has a publishing rate of over 73,000 videos each year. They currently have a total of 549,000 videos. This is a staggering amount of videos, with around 200 videos being posted a day.

## Plot Example:
![Subscriber count and Scaled Subscriber for countries](scaled_unscaled_country.png)

## Data Source:

[Kaggle-TopYoutubers](https://www.kaggle.com/datasets/mubashirsidiki/top-50-youtube-channels-by-subscribers?resource=download)

[Worldometers-Population Data](https://www.worldometers.info/world-population/population-by-country/)
