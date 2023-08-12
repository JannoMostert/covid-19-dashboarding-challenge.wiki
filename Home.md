# Covid-19 Dashboard Challenge wiki


The solution will focus on the **USA** because the available Covid-19 and geographical datasets are most complete for this country. However, the solution can be scaled to other countries if similar datasets exist.

The analysis should be focussed on being as granular as possible to more accurately determine where test locations are needed. National data isn't helpful, nor will state level data be because it's not specific enough for location analysis. **County level data** will be required which is more actionable for local municipalities. By knowing the granularity of the datasets it focusses the analysis on the most relevant public datasets available.

Due to the above mentioned limits along with limited knowledge and resources to interpret all of the available medical and geographical data, the analytical approach will be focussing on:
* Identifying population metrics such as population, age and income
* Identifying the number of cases and deaths per county
* Identifying the hospital resources available per county

## Three questions should be answered
1.  **Where are temporary test centres mostly needed?**   
Test centres are mostly needed where the Covid-19 positive cases are the highest.

2.  **Where are volunteers mostly needed for elderly care?**  
Volunteers will be mostly needed where the age distribution of the county population is higher with high elderly positive case numbers. Elderly is determined as 65+.

3.  **Where are temporary care centres mostly needed?**  
Care centres will be mostly be needed where hospital staff and medical facilities per 1000 people in the county are lower, where the positive cases are higher, and where the deaths are high.

Given the above three questions and the metrics required to aid the decision making for each one, a table can be built containing COVID-19 case info, population info and medical resource info on a county and monthly level. Per month each county can be compared with each other through a heat map. The colours of the heat map can be determined based on the different metrics that help identify whether test centres, volunteers for elderly care and case centres are needed.

All metrics will be converted to a "per 1000 people in the county" metric so that counties can be compared with each other.

## Tableau dashboard
The Tableau dashboard has been published to Tableau public and can be access [here](https://public.tableau.com/views/Covid19ChallengeDashboard/TestCentreDashboard?:language=en-US&publish=yes&:display_count=n&:origin=viz_share_link)

</p>

