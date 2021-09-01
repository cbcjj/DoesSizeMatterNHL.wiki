**Background**
This is the first of (hopefully) 32 generally arbitrary analyses of a NHL datasets. First and foremost, this is mainly a repository for myself and a way for me to stave away boredom and force myself to learn R. This entire series will be driven by my personal interests and while the everything is clearly public, I have no intention of stepping beyond a mere exploratory analysis of seemingly innocuous issues.

I've obtained salary data from Rob Vollman's website and metrics from MoneyPuck. 

For pure simplicity, the first analysis is simply a linear regression to see if height alone is capable of predicting literally anything. They say bigger is alway s better; taller players have a larger reach, have the physical edge, are harder to defend but as an avid fantasy hockey player, I've wondered if this has any consequential impacts on scoring and other metrics.

Hence, I present the first of my 32 personal statistical thoughts.

I identified 3 general areas of interest:
* Offensive Statistics
>*Goals
>*Primary Assists
>*Secondary Assists
>*Rebounds
>*Shots on Goal
>*Corsi Percentage

*Physicality Statistics
>*Hits

*Defensive Statistics
>*Blocks
>*Shot attempts against while the player in on the ice

I simply ran a univariate linear regression against each of the above variables an height.

**Results**
Among the the offensive statistics, height was statistically associated with each of goals, primary assists, secondary assists, rebounds, shots on goal and corsi. Each of these statistics decreased with an increase in height but any predictive ability of this seems a bit nonsensical, especially considering the highest R^2 in any analysis is 0.002. 

Height was associated with more hits which make sense if you assume bigger players want to hit more but again, the R^2 is 0.0002 so physical size (at least alone) likely doesn't impact physicality.

Finally, there is no clear association between height and blocks or shot attempts against either. Thus there is consistency in the fact that height alone, is a pretty useful predictive marker. That being said, the sole purpose of this analysis isn't just to investigate these associations but mainly to keep busy and by that metric, I've successfully killed an entire afternoon.