**Background**
This is the first of (hopefully) 32 generally arbitrary analyses of a NHL datasets. First and foremost, this is mainly a repository for myself and a way for me to stave away boredom. This entire series will be driven by my personal interests and while the everything is clearly public, I have no intention of stepping beyond a mere exploratory analysis of seemingly innocuous issues.

I've obtained salary data from Rob Vollman's website and metrics from MoneyPuck. 

For pure simplicity, the first analysis is simply a linear regression to see if height alone is capable of predicting anything. They say bigger is always better; taller players have a larger reach, have the physical edge, are harder to defend but I've wondered if this has any statistically consequential impacts on scoring and other metrics.

Hence, I present the first of my 32 statistical thoughts.

I identified 3 general areas of interest:
*Offensive Statistics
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

I simply ran a univariate linear regression against each of the above variables and height.

**Results**
Among the the offensive statistics, height was statistically and negatively associated with each of goals (beta:-0.1316, p<2e-16), primary assists (beta:-0.09772, p<2e-16), secondary assists (beta:-0.031753, p:0.000529), rebounds (beta:-0.033881, p:0.000366), shots on goal (beta:-0.4159, p:0.000582) and corsi (beta:-0.0053963, p:2.97e-16). Each of these statistics decreased with an increase in height but any predictive ability of this seems a bit nonsensical, especially considering the highest R^2 in any analysis is 0.002. 

Height was associated with more hits (beta:1.1682, p<2e-16) which make sense if you assume bigger players want to hit more but again, the R^2 is 0.0006so physical size (at least alone) likely doesn't impact physicality.

Finally, there is no clear association between height and blocks (beta:0.99943, p<2e-16, R^2:0.006025)) or shot attempts against (beta:6.105, p:1.06e-9, R^2:0.0009277) either. Thus there is consistency in the fact that height alone, is a pretty useless predictive marker. However, height may simply be a useless marker because all players in the NHL are sufficiently large where any incremental increase in height beyond the average height does not confer any tangible on-ice benefits. For example, so long as any player is with in 0.5 to 1 standard deviation of the average height, perhaps that is sufficient when it comes to physical attributes.