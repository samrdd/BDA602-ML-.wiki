As mentioned in the data set part, all the features used for this project are created by using the base ball data set and some features are created after observing some patterns between the pair of predictors. Moreover, some features are used from the box_score table such as temperature, wind_speed etc.

In summary **`120 features`** were created in this project which includes team batting stats, team pitching stats, starting pitcher stats and some game stats using **50 days and 100 days [Rolling Average](https://en.wikipedia.org/wiki/Moving_average)** method.

> Note : Rolling average is used because if statistics were calculated using the entire game data and in the testing of the model, the model will be cheating

## Batting Features

* These features are calculated using the `team_batting_counts` table by using the mentioned formulae.
* To learn more about each feature, click on the wiki link provided.
* For the custom features the formula has been provided

#### [Batting Average](https://en.wikipedia.org/wiki/Batting_average_(baseball))

* In [baseball](https://en.wikipedia.org/wiki/Baseball), batting average (BA) is determined by dividing a player's [hits](https://en.wikipedia.org/wiki/Hits_(baseball)) by their total [at-bats](https://en.wikipedia.org/wiki/At-bats).
* It is usually rounded to three decimal places and read without the decimal, but here it is not rounded since we are running model on these.

                                   `batting Average = Hit/Atbat`



#### Home Runs per Hit

                                   `Home Runs per hit = HomeRuns/Hit`

#### Home Run Ratio
* This is the ration of home runs scored to Atbat

                                    `HRR = Home Runs/ Atbat`

#### [Total Average](https://en.wikipedia.org/wiki/Total_average)
* The is in calculating bases and outs while considering [hits](https://www.baseball-reference.com/bullpen/Hits), [walks](https://www.baseball-reference.com/bullpen/Walks), [HBP](https://www.baseball-reference.com/bullpen/HBP), [CS](https://www.baseball-reference.com/bullpen/CS), [SB](https://www.baseball-reference.com/bullpen/SB) and [GIDP](https://www.baseball-reference.com/bullpen/GIDP).

              ![TA](https://user-images.githubusercontent.com/112463843/208279971-0989f63f-36ef-48bf-bb70-628b505f79f1.png)









