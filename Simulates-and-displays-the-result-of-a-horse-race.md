## Overview
Create a console application that simulates and displays the result of a horse race.

## Requirements
Be able to set up a configurable race of between 4 and 16 horses (runners).
Each runner must:

- Be able to be given a name and as per the British Horseracing Authority rules, be a maximum of 18 characters long (A-Z only including spaces)
- Be able to be given a valid UK fractional odds price. This is in the string format of “x/y” where x and y are integer numbers greater than 1 e.g 2/1, 10/1, 5/2

There must be a ‘Run Race’ command button that will only be enabled all horse names and odds are entered and the race margin is between 110% and 140%.

To calculate the margin firstly convert each fractional odds into it’s decimal equivalent which is numerator divided by denominator and then add one. Divide 100 by each decimal equivalent and sum up all of these answers, to give the margin to 2 decimal places. For example with 4 horses priced at 1/2, 2/1, 3/1 and 8/1 the margin would be (100/1.5)+(100/3)+(100/4)+(100/9) = 66.66+33.33+25+11.11 = 136.1%

When the ‘Run Race’ button is pressed, the winner of the race should be clearly displayed.
The winner is calculated by working out the percentage chance of each runner. This is calculated as a percentage of the individual margins to the total margin. e.g. the runner at odds of 1/2 in the margin example would have a (66.66 / 136.1)*100 = 48.97% chance of winning. Once you have each runners chance of winning, create a routine to randomly pick the winner based on these percentages.

## Unit test
Test that for a given race, over the course of 1,000,000 iterations of calculating the winner, the results are within 2% either way for each runner. E.g. if a runner has a 48% chance of winning then over a 1,000,000 races it would be expected to win somewhere between 460,000 and 500,000 times.

All code should be written in C# and target the .NET framework library version 4.6 or higher, or .NET core.  
Please check all code and send to us in one of this way:

- into a publicly accessible repository on GitHub and send us a link to your repository
- create a zip file (with your name) of your solution and send it to us

