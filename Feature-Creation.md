As mentioned in the data set part, all the features used for this project are created by using the base ball data set and some features are created after observing some patterns between the pair of predictors. Moreover, some features are used from the box_score table such as temperature, wind_speed etc.

In summary **`120 features`** were created in this project which includes team batting stats, team pitching stats, starting pitcher stats and some game stats using **50 days and 100 days [Rolling Average](https://en.wikipedia.org/wiki/Moving_average)** method.

> Note : Rolling average is used because if statistics were calculated using the entire game data and in the testing of the model, the model will be cheating

## Batting Features

* These features are calculated using the `team_batting_counts` table by using the mentioned formulae.
* To learn more about each feature, click on the wiki link provided.
* For the custom features the formula has been provided

#### Batting Average[wiki](https://en.wikipedia.org/wiki/Batting_average_(baseball))

* In [baseball](https://en.wikipedia.org/wiki/Baseball), batting average (BA) is determined by dividing a player's [hits](https://en.wikipedia.org/wiki/Hits_(baseball)) by their total [at-bats](https://en.wikipedia.org/wiki/At-bats).
* It is usually rounded to three decimal places and read without the decimal, but here it is not rounded since we are running model on these.

`batting Average = Hit/Atbat`



#### Home Runs per Hit
`Home Runs per hit = HomeRuns/Hit`

#### Home Run Ratio
* This is the ration of home runs scored to Atbat
`HRR = Home Runs/ Atbat`

#### Total Average[wiki](https://en.wikipedia.org/wiki/Total_average)
* The is in calculating bases and outs while considering [hits](https://www.baseball-reference.com/bullpen/Hits), [walks](https://www.baseball-reference.com/bullpen/Walks), [HBP](https://www.baseball-reference.com/bullpen/HBP), [CS](https://www.baseball-reference.com/bullpen/CS), [SB](https://www.baseball-reference.com/bullpen/SB) and [GIDP](https://www.baseball-reference.com/bullpen/GIDP).
`TA= {TB+HBP+BB+SB}/{AB-H+CS+GIDP}`

#### Walk to Strikeout[wiki](https://www.baseball-reference.com/bullpen/Strikeout-to-walk_ratio)

* number of base on balls divided by number of strikeouts
                                       `Walk to strike out = BB/K`

#### OBP (On Base Percentage)[wiki](https://www.baseball-reference.com/bullpen/On_base_percentage)
* It is a measure of how often a batter reaches base
                                        `OBP = (H+BB+HBP)/ (AB+BB+HBP+SF)`

#### Isolated Power
* IP = ([Total Bases](https://www.baseball-reference.com/bullpen/Total_bases) - Hit)/Atbat

#### Stolen Base Percentage (SBP)  [(wiki)](https://en.wikipedia.org/wiki/Stolen_base_percentage)









