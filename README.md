# Effects of Marijuana Legalization on Car Accidents
A simple difference in differences analysis to explore whether marijuana legalization has led to any significant effect on automotive accidents.

# Crash Rates After Legalization of Recreational Marijuana in Colorado and Washington D.C.
### Kinsey Hall, Sebastian Steen

## Motivation and Research Question

Colorado made history on December 10, 2012 when it became the first state to legalize recreational 
marijuana in the United States. Decriminalization and legalization of marijuana has 
since spread as a common trend throughout America as it becomes less of a partisan issue, with
liberal and conservative states alike following suit in relaxing policy on cannabis. The federal
government still recognizes marijuana as a Schedule I drug that is illegal under federal law. The
legalization of recreational marijuana has created a new age of public policy regarding drug
usage, and policymakers aim to use the lessons they have learned from regulating alcohol and
tobacco in order to best serve the public health as well as consumer and producer interests.
Policymakers must use the data available from pioneer states such as Colorado to make well
informed decisions about the legalization or decriminalization of cannabis. The importance of
analyzing the costs and benefits of legalizing recreational marijuana led us to inquire about the
causal relationship between marijuana and car crashes. Using crash data from two different states
before and after the legalization of recreational marijuana, we will examine if there is a casual
relationship between cannabis legalization and car crashes using a regression discontinuity
research design.

## Literature

Since the legalization of marijuana is highly contested in some states, there is an
abundance of available research on this topic. One impactful study from the American Journal of
Public Health analyzed the impact of marijuana legalization in Colorado and Washington on
crash fatality rates using a difference in differences approach 1 . By comparing yearly changes in
crash fatality rates and controlling for time trends and state-specific differences, this study found
that post-legalization crash fatality rates did not significantly differ from the control states. This
study provides useful insight by demonstrating that while there may be a causal impact on crash
rates, legalization of cannabis may not cause a significant increase in fatal car crashes. Literature
on this topic is incredibly important for providing valuable information to policymakers when
writing legislation on recreational marijuana usage.

## Identification Challenges

While this topic is fairly straightforward, there are some identification issues that we faced
along the way while trying to identify this causal relationship. There is a chance that marijuana
legalization has no effect on the behavior of drivers. This would be attributed to legalization not
changing the likelihood of an individual driving under the influence of
marijuana. Furthermore, identification may be a problem regarding the discontinuity at the date of
legalization. It is possible that legalization does not have an immediate effect on drivers’ behaviors
but rather gradually changes as the populace gets comfortable with legal access to
marijuana. In Colorado, there is a more demonstrable identification challenge as they legalized
marijuana in December 2012 but did not provide state-licensed retail sales until January 2014. This
delay in state-endorsed sales could distort results by deferring the effects of marijuana on the
populace. It is also possible that driving under the influence of marijuana does not have much of an
effect on a driver’s behavior or ability which would make the assumption of this
study’s unobservables negligible. Moreover, there is a chance that people under the influence of
marijuana (as opposed to alcohol) are less confident about their driving abilities in the moment
which may affect the propensity of these individuals to drive when they are incapacitated. There
could also be a substitution effect when marijuana legalization happens because risky drivers could
substitute their alcohol use with marijuana use. In this case, the effects of marijuana legalization
become harder to measure, especially when considering the differences in how alcohol and
marijuana respectively affect a driver&#39;s abilities and sensibilities.

## Identification Approach

While not all the identification challenges could be met with the data available, we believe
that creating a regression discontinuity model would be the best approach to finding a causal
relationship between weed legalization and crash rates. Regression discontinuity creates a
valuable natural experiment to examine whether crash rates change with the running variable date.
We also considered using a difference in difference regression model, however, there are
major complications in finding two states with similar crash rate trends. Conceptually, if
individuals were highly responsive to legalization by changing their driving behavior before and
after the day of legalization in regards to driving under the influence of marijuana, this would

show very clearly on a regression discontinuity. Using this analysis, the treatment is legalization
of marijuana, the independent variable is the binned days and months with a discontinuity line at
the date of legalization, and the dependent variable is the crash rates. We seek to examine if there
is a treatment effect on crash rates through the treatment of legalizing marijuana.

## Data

The Colorado Department of Transportation has recorded crash data from 2010-2019 for
the purpose of improving traffic safety and road conditions. The crash listing system records
every car crash reported along with basic information about the crash. The most significant
challenge with this data was converting individual crashes into a rate. By converting the
individual crash data into a daily crash rate per 100,000 people using yearly population data, we
were able to standardize this data. There is available data on the alcohol impairment of the driver,
but unfortunately there is not reporting on other impairment such as marijuana.
The data used represents the crashes reported by the District Department of Transportation
inside the metropolitan area of Washington DC. The data extracted from them includes data from
2010 to 2020 as marijuana legalization was implemented there on 26 February 2015. The
approach was identical to the one on Colorado, as daily and monthly crashes were divided by
population in order to find the crash rates per 100,000 people within those particular timeframes.
The impairment of the driver, however, was not adequately reported on before 2015 to formulate
any approach that includes this variable for a deeper understanding of the trends of marijuana
legalization.

## Results

Total crashes in the state of Colorado went from 100,984 crashes in 2012 from 107,675 in
2013. However, this information does not tell us anything about the causal relationship between
marijuana being legalized in December 2012 because it does not take into account the natural
increase in crash rate or other controls. Using a regression discontinuity method, we were able to
generate a regression analysis table shown below.

<img width="1820" height="421" alt="image" src="https://github.com/user-attachments/assets/0e3ef1cd-0858-4ee1-8554-160e55da7713" />


Using a linear regression discontinuity this table asserts that at the discontinuity, holding
all else constant, the crash rate increases by .3048 per 100,000 people with a statistical
significance of 0.001. These results tentatively show that there may be a casual relationship
between legalization of marijuana and increasing crash rates. The discontinuity is signified by
the red line at day 1074, which represents December 10, 2012 in this data set.

<img width="1315" height="906" alt="image" src="https://github.com/user-attachments/assets/2cf44de1-2e28-46f9-91a9-b22c21bcc762" />


Examining a scatterplot of the daily crash rate data from 2010-2017 gives a similar
impression as the table. There is a slight jump in the data on December 10th, 2012, implying
there is some sort of regression discontinuity present. However, there also may be nonlinearities
in the data, so we conducted a regression analysis that included the possibility for nonlinear
slopes as well.

<img width="1820" height="543" alt="image" src="https://github.com/user-attachments/assets/27c5ed13-d163-47a0-9ae1-d0b9fd23bf07" />


This table shows a discontinuity increase of 0.2765 crashes per 100,000 holding all else
constant, however, this result was only statistically significant to 0.05 and none of the nonlinear
slope coefficients showed any statistical significance. Thus, it best serves this analysis to use

linear data. The scatterplot backs up this assertion, as crash rates appear to rise steadily monthly.
However, since this data reports crash rates daily, it appears to be cluttered and the density of
data may be covering a clearer representation of a casual relationship. By reducing the data to
monthly bins, we recreate a similar scatter plot demonstrating a regression discontinuity model
of month on crash rate.

<img width="1325" height="930" alt="image" src="https://github.com/user-attachments/assets/2cc629db-a859-4975-8c57-eb61a209242a" />


This adjustment to monthly crash rates provides a clearer picture of what happens at the
discontinuity. The jump appears to be much larger, and the slope appears to increase after the
discontinuity date. However, it is important to see if these coefficients are statistically significant.

<img width="1818" height="467" alt="image" src="https://github.com/user-attachments/assets/c52131bd-b9f3-4aa8-add5-4eeda12c40af" />


The monthly data finds similar results as the daily data with nonlinearities in the sense
that the discontinuity coefficient or the treatment effect is only statistically significant to 0.05,
which is not enough to consider this a causal relationship. We adjusted the monthly data for
nonlinearities as well, which showed similarly insignificant results as demonstrated in the table
below.

<img width="1818" height="541" alt="image" src="https://github.com/user-attachments/assets/e970826b-1c11-4265-912a-d2d03a6b12c2" />


This table asserts that there is no statistically significant treatment effect of legalization of
marijuana on crash rates, and that there is not a statistically significant nonlinearity present in
this data. Overall, these mixed results lead us to conclude that there may have been a treatment
effect of the legalization of marijuana in Colorado, however there must be more research
conducted in order to determine the significance or magnitude of this effect. Using the nonlinear
daily crash rates, we can assert that there may be a .3048 increase in daily crash rate after the
legalization of cannabis, which can be attributed to a heightened rate of driving under the
influence of marijuana after legalization.
The first step to analyzing Washington DC was to ensure that the correct function was used
for the regression analysis. Crash rates in Washington DC followed a typical quadratic trend both
before and after weed legalization so a binomial base is used. Next, a summary of statistics was
utilized to examine whether there is any statistical significance in the discontinuity of marijuana
legalization on daily cash rates.

<img width="1820" height="854" alt="image" src="https://github.com/user-attachments/assets/662a992b-d806-4169-91de-8da25a3dc066" />


It seems Washington DC actually experienced a marked increase in crash rates before and
after marijuana legalization. There is a strong statistical significance as the causal effect of the
discontinuity is over three times the threshold for statistical significance.
To better visualize and understand the results, a scatterplot is utilized. The dotted red line
represents the day of legalization with day 1883 representing the date of legalization.

<img width="1315" height="933" alt="image" src="https://github.com/user-attachments/assets/9f73f754-3188-4341-923b-3f461f14b537" />


A key takeaway from this graph would be the consistent downward quadratic trend in crash
rates indicating that there is a general downward trajectory for crash rates in the DC area. This
could be due to a trend of people substituting car rides for public transport and vice versa, which
is not as feasible in Colorado. For a cleaner view of the data, monthly data can be compiled into a
discontinuity graph as well.

<img width="1315" height="924" alt="image" src="https://github.com/user-attachments/assets/0a8b43ab-f945-4d0f-b4d7-5964f01bc207" />


While a discontinuity is still present, the monthly graph has to be taken with a grain of salt
as yearly population data was used for monthly crash rates. Since Washington DC legalized
marijuana in January 2015, the population increase between December 2014 and January 2015
will cause the regression discontinuity to be smaller than expected.
In Washington DC, these results imply a small causal relationship between cannabis
legalization and an increase in car accidents. The most probable reason would be the increase in
the propensity to drive under the influence of marijuana after legalization.

## Conclusion

Assuming that a higher crash rate leads to a higher crash mortality rate, the results we attain
are inconsistent with the NCBI study “Crash Fatality Rates After Recreational Marijuana
Legalization in Washington and Colorado” that claims there are no clinically significant effects on
marijuana legalization and traffic fatalities. However, these two studies can be consolidated by
assuming that driving under the influence of marijuana leads to a significant rise in only minor car
accidents which are far less likely to result in fatal injuries. Washington DC appears to have a
clearer increased rate in their crash rate than Colorado, which could lead to future research on
differing treatment effects in urban and rural areas or the impact of accessible public
transportation on this effect.

## Works Cited

Aydelotte, Jayson D et al. “Crash Fatality Rates After Recreational Marijuana Legalization in
Washington and Colorado.” American journal of public health vol. 107,8 (2017):
1329-1331. doi:10.2105/AJPH.2017.303848
Crashes in DC. (2010-2020). Open Data DC in the Office of the Chief Technology Officer. Web.
9 June, 2022. https://opendata.dc.gov/datasets/DCGIS::crashes-in-dc/about
Hickenlooper, Governor John W. “Experimenting with pot: the state of Colorado&#39;s legalization of
marijuana.” The Milbank quarterly vol. 92,2 (2014): 243-9.
doi:10.1111/1468-0009.12056
Swenka, David. Crash Data. (2010-2017). Colorado Department of Transportation. Web. 9 June,
2022. https://www.codot.gov/safety/traffic-safety/data-analysis/crash-data
