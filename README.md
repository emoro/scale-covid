# scale-covid


Multi-resolution analyses of mobility networks for the paper. Two periods: normal (all 2019) and lockdown (2020-03 to 2020-06). 

Each csv file is a table for a period and resolution with this information:

- GEOID: geoid of the county
- community: id of the community they belong to
- cbas: id of the CBSA the county belongs to. It could be `NA` if they are not part of any CBSA
- state: name of the state
- resolution: resolution used in the community-finding algorithm.
