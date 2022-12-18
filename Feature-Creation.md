As mentioned in the data set part, all the features used for this project are created by using the base ball data set and some features are created after observing some patterns between the pair of predictors. Moreover, some features are used from the box_score table such as temperature, wind_speed etc.

In summary **`120 features`** were created in this project which includes team batting stats, team pitching stats, starting pitcher stats and some game stats using **50 days and 100 days [Rolling Average](https://en.wikipedia.org/wiki/Moving_average)** method.

> Note : Rolling average is used because if statistics were calculated using the entire game data and in the testing of the model, the model will be cheating

## Batting Features

These features are calculated using the `team_batting_counts` table by using the mentioned formulae. To learn more about each feature, click on the wiki link provided. For the custom features the formula has been provided

* #### Batting Average [(wiki)](https://en.wikipedia.org/wiki/Batting_average_(baseball))

> In [baseball](https://en.wikipedia.org/wiki/Baseball), batting average (BA) is determined by dividing a player's [hits](https://en.wikipedia.org/wiki/Hits_(baseball)) by their total [at-bats](https://en.wikipedia.org/wiki/At-bats).It is usually rounded to three decimal places and read without the decimal, but here it is not rounded since we are running model on these.
`batting Average = Hit/Atbat`


* #### Home Runs per Hit
> `Home Runs per hit = HomeRuns/Hit`

* #### Home Run Ratio
> This is the ration of home runs scored to Atbat
`HRR = Home Runs/ Atbat`

* #### Total Average [(wiki)](https://en.wikipedia.org/wiki/Total_average)
> The is in calculating bases and outs while considering [hits](https://www.baseball-reference.com/bullpen/Hits), [walks](https://www.baseball-reference.com/bullpen/Walks), [HBP](https://www.baseball-reference.com/bullpen/HBP), [CS](https://www.baseball-reference.com/bullpen/CS), [SB](https://www.baseball-reference.com/bullpen/SB) and [GIDP](https://www.baseball-reference.com/bullpen/GIDP).
`TA= {TB+HBP+BB+SB}/{AB-H+CS+GIDP}`

* #### Walk to Strikeout [(wiki)](https://www.baseball-reference.com/bullpen/Strikeout-to-walk_ratio)
> number of base on balls divided by number of strikeouts
                                       `Walk to strike out = BB/K`

* #### OBP (On Base Percentage) [(wiki)](https://www.baseball-reference.com/bullpen/On_base_percentage)
> It is a measure of how often a batter reaches base
                                        `OBP = (H+BB+HBP)/ (AB+BB+HBP+SF)`

* #### Isolated Power
> IP = ([Total Bases](https://www.baseball-reference.com/bullpen/Total_bases) - Hit)/Atbat

* #### Stolen Base Percentage (SBP) [(wiki)](https://en.wikipedia.org/wiki/Stolen_base_percentage)
> `SB% = SB/(SB+CS)`
* #### BABIP [(wiki)](https://www.mlb.com/glossary/advanced-stats/babip)
> BABIP(Base on Balls in play) measures a player's batting average exclusively on balls hit into the field of play, removing outcomes not affected by the opposing defense (namely home runs and strikeouts).
`BABIP = (H - HR)/(AB - K - HR + SF)`

## Pitcher Features
* #### BB per 9 IP [(wiki)](https://www.baseball-reference.com/bullpen/Bases_on_balls_per_9_innings_pitched) 
> The average number of [walks](https://www.baseball-reference.com/bullpen/Walk) a [pitcher](https://www.baseball-reference.com/bullpen/Pitcher) allows over 9 [innings](https://www.baseball-reference.com/bullpen/Inning).

* #### H per 9IP [(wiki)](https://www.baseball-reference.com/bullpen/Hits_allowed_per_nine_innings)
> Average number of [base hits](https://www.baseball-reference.com/bullpen/Base_hits) by a [pitcher](https://www.baseball-reference.com/bullpen/Pitcher) in nine [innings pitched](https://www.baseball-reference.com/bullpen/Innings_pitched)
* #### K per 9IP [(wiki)](https://www.baseball-reference.com/bullpen/Strikeouts_per_nine_innings)
> Strikeouts times nine divided by innings pitched ([Strikeouts per 9 innings pitched](https://www.baseball-reference.com/bullpen/Strikeouts_per_9_innings_pitched))

* #### ERA [(wiki)](https://www.baseball-reference.com/bullpen/Earned_run_average)
>It is expressed as an average number of opponents' [earned runs](https://www.baseball-reference.com/bullpen/Earned_run) scored per notional nine inning game `ERA = (Earned Runs Allowed * 9) /IP`

* #### WHIP [(wiki)](https://en.wikipedia.org/wiki/Walks_plus_hits_per_inning_pitched)
>In [baseball statistics](https://en.wikipedia.org/wiki/Baseball_statistics), walks plus hits per inning pitched (WHIP) is a [sabermetric](https://en.wikipedia.org/wiki/Sabermetrics) measurement of the number of [baserunners](https://en.wikipedia.org/wiki/Baserunning#Becoming_a_runner) a [pitcher](https://en.wikipedia.org/wiki/Pitcher) has allowed per [inning pitched](https://en.wikipedia.org/wiki/Innings_pitched). `WHIP = (BB+H)/IP`
* #### DICE [(wiki)](https://en.wikipedia.org/wiki/Defense-Independent_Component_ERA)
>Defense-Independent Component ERA (DICE) is a 21st-century variation on [Component ERA](https://en.wikipedia.org/wiki/Component_ERA), one of an increasing number of [baseball](https://en.wikipedia.org/wiki/Baseball) [sabermetrics](https://en.wikipedia.org/wiki/Sabermetrics) that fall under the umbrella of [defense independent pitching statistics](https://en.wikipedia.org/wiki/Defense_independent_pitching_statistics). DICE was created by [Clay Dreslough](https://en.wikipedia.org/wiki/Clay_Dreslough) in 2001.
>DICE is an improvement on CERA that removes the contribution of the pitcher's defense, instead estimate a pitcher's ERA from the components of his pitching record that don't involve defense. These are home runs, walks, hit batters and [strikeouts](https://en.wikipedia.org/wiki/Strikeout).

> ![image](https://user-images.githubusercontent.com/112463843/208281355-8f5f0a74-eb37-4255-891b-d9f6e57e7d39.png)


* #### OBA [(wiki)](https://en.wikipedia.org/wiki/Batting_average_against)
>In [baseball statistics](https://en.wikipedia.org/wiki/Baseball_statistics), batting average against (denoted by BAA or AVG), also known as opponents' batting average (denoted by OBA),[[a]](https://en.wikipedia.org/wiki/Batting_average_against#cite_note-2) is a statistic that measures a [pitcher](https://en.wikipedia.org/wiki/Pitcher)'s ability to prevent [hits](https://en.wikipedia.org/wiki/Hit_(baseball_statistics)) during official [at bats](https://en.wikipedia.org/wiki/At_bat). It can alternatively be described as the league's hitters' combined [batting average](https://en.wikipedia.org/wiki/Batting_average_(baseball)) against the pitcher.
>
![image](https://user-images.githubusercontent.com/112463843/208281438-5e8be470-0c4e-4815-aab3-cca81361a038.png)
>* H is the number of [hits](https://en.wikipedia.org/wiki/Hit_(baseball)) allowed by the pitcher
>* BF is the number of [batters faced](https://en.wikipedia.org/wiki/Batters_faced)
>* BB is the number of [base on balls](https://en.wikipedia.org/wiki/Base_on_balls)
>* HBP is the number of [hit batsmen](https://en.wikipedia.org/wiki/Hit_by_pitch)
>* SH is the number of [sacrifice hits](https://en.wikipedia.org/wiki/Sacrifice_hit)
>* SF is the number of [sacrifice flies](https://en.wikipedia.org/wiki/Sacrifice_fly)
>* CINT is the number of [catcher's interference](https://en.wikipedia.org/wiki/Catcher%27s_interference)
* #### Strike to Walk out [(wiki)](https://en.wikipedia.org/wiki/Strikeout-to-walk_ratio)
>In [baseball statistics](https://en.wikipedia.org/wiki/Baseball_statistics), strikeout-to-walk ratio (K/BB) is a measure of a [pitcher](https://en.wikipedia.org/wiki/Pitcher)'s ability to control pitches, calculated as [strikeouts](https://en.wikipedia.org/wiki/Strikeout) divided by [bases on balls](https://en.wikipedia.org/wiki/Base_on_balls).
`K/BB`

## Starting pitcher Features

Starting pitcher is the person who starts the game. He is one of the main part of the base ball game. So the starting pitcher stats may play an important role in deciding the game winning. Apart from the features created for team pitcher features, some of the are created extra for starting pitchers.

* #### Innings Finished











