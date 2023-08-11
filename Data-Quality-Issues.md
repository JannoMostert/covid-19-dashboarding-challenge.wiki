# Data Quality Issues

Public data sources aren't always trust worthy as their could be definition differences between key geopgraphical datasets such as census counts, or simple mistakes such as cumulative data that isn't always cumulative.

Below is such an example from a USA Fact Summary dataset:

<img width="1224" alt="image" src="https://github.com/JannoMostert/covid-19-dashboarding-challenge/assets/57058488/9e42931c-50a0-4560-85f0-d8108a5a0b68"> </p>

The example is a query that looks at the number of confirmed cases and deaths to date for Augusta County. You will see that from 10 July 2023 to 11 July 2023 the confirmed case and deaths actually drop, which is impossible for cumulative fields. This happens thousands of times in other datasets for other counties which stresses the fact that public datasets require extensive quality checking before using or reporting from.

Another example is with the public dataset coming from **`bigquery-public-data.covid19_aha.staffing`** AND **`bigquery-public-data.covid19_aha.hospital_beds`**. In the screenshot below you will see duplicate entries for the same county.

<img width="1033" alt="image" src="https://github.com/JannoMostert/covid-19-dashboarding-challenge/assets/57058488/94f1121a-8c25-4444-bb7e-28f13824b3ee">
