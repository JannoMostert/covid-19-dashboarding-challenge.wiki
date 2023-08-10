# Covid-19 Dashboard Challenge wiki


The solution will focus on the **USA** because the available Covid-19 and geographical datasets are most complete for this country. However, the solution can be scaled to other countries if similar datasets exist.

The analysis should be focussed on being as granular as possible to more accurately determine where test locations are needed. National data isn't helpful, nor will state level data be because it's not specific enough for location analysis. **County level data** will be required which is more actionable for local municipalities. By knowing the granularity of the datasets it focusses the analysis on the most relevant public datasets available.

Due to the above mentioned limits along with limited knowledge and resources to interpret all of the available medical and geographical data, the analytical approach will be focussing on:
* Identifying the number of cases and deaths per county
* Identifying the areas where people are more or less likely to where a mask
* Identifying county population density
* Identifying the age distribution of each county
* Identifying the number of vaccination centres that residents can access
* Identifying the hospital resources available per county

## Three questions should be answered
1.  **Where are temporary test centres mostly needed?**   
Test centres are mostly needed where the Covid-19 positive cases are the highest.

2.  **Where are volunteers mostly needed for elderly care?**  
Volunteers will be mostly needed where the age distribution of the county population is higher with high elderly positive case numbers. Elderly is determined as 65+.

3.  **Where are temporary care centres mostly needed?**  
Care centres will be mostly needed where hospital staff and medical facilities per 1000 people in the county is lower, where the positive cases are high, and where the deaths are high.


**Each county will have 2 metrics** contributing to its need for either a test centre, or volunteers or care centres, or all 3:
1. The first is the **"Need Variable"** for each of the questions (and establish what is "good" or "bad" within the USA setting). For example what is the need in county X for test centres.
2. Then a **"Risk Variable"** will be used which describes behaviour of people for that county. This is composed from the likelihood of wearing a mask and the mobility change of people.

The need variable identifies the state of the scenario at that moment in time, and the risk variable identifies the potential future change that could occur in the county. A county with a high need for a resource and a high risk should very much be considered for any of the 3 questions stated earlier 

</p>
