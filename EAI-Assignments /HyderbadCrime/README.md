# A Knowledge Graph of Property Crime in India Using RDF, SPARQL and Protégé

A knowledge graph of property crime in India is built in RDF, queried with SPARQL, and inspected in Protégé. A Kaggle crime dataset is cleaned and restricted to four property crime types, and the resulting 7,629 incidents are converted into a graph of 98,131 triples. Three defined classes are classified by the HermiT reasoner, the reasoner results are checked against independent pandas counts, and counts and rates are computed with SPARQL queries. The dataset is believed to be generated, so the results are presented as a demonstration of the method and not as findings about real crime.

**Keywords:** knowledge graph, RDF, SPARQL, ontology, Protégé, crime data

## Contents

1. [Introduction](#1-introduction)
2. [The Data](#2-the-data)
3. [Tools and Their Selection](#3-tools-and-their-selection)
4. [Ontology Design](#4-ontology-design)
5. [Defined Classes and DL Queries](#5-defined-classes-and-dl-queries)
6. [SPARQL Queries](#6-sparql-queries)
7. [Visualisation](#7-visualisation)
8. [Limitations](#8-limitations)
9. [Conclusion and Future Work](#9-conclusion-and-future-work)
10. [References](#references)

## 1. Introduction

The same approach as in the Hyderabad travel planner is followed in this project: a knowledge graph is built in RDF, queried, and inspected in Protégé. Crime is the subject this time. It was initially intended that Telangana pickpocket and thief records be used, but individual offender records are not published as open data, and they could not be found on Kaggle either. Only aggregated data are made public, so the scope was widened to India and a Kaggle crime dataset was used, with only property crimes being kept. The Hyderabad records are used as a smaller slice for the work in Protégé.

Crime incidents, the city in which each incident occurred, the type of crime, the weapon (if one was recorded), the victim's age and gender, and whether and when the case was closed are described by the graph. On top of the data, a few classes into which incidents are sorted by a reasoner, such as open cases and armed incidents, were defined, and SPARQL queries for counts and rates were written.

## 2. The Data

### 2.1 Source

The data are taken from the Indian Crimes Dataset on Kaggle [[1]](#references). The dataset is made up of 40,160 rows and 14 columns: report number, date reported, date of occurrence, time of occurrence, city, crime code, crime description, victim age, victim gender, weapon used, crime domain, police deployed, case closed and date case closed. The dataset is described on the Kaggle page as crime data for 2023, but the dates in the file run from 1 January 2020 to 31 July 2024, so 2024 is covered only partially. The origin of the rows is not stated on the page.

No information about offenders, no faces, and no type of place such as a bus stand or a market is contained in the data. Person-level offender photos in India are made public only as alerts through official channels, for example the Proclaimed Offenders section of the CCTNS citizen portal [[3]](#references), and are not open data. For that reason, no offender or face layer was built from real records.

### 2.2 Scope

Twenty-one crime categories are contained in the dataset. Because no pickpocketing category exists, the original idea could not be followed exactly. Four property crimes were retained: burglary, robbery, shoplifting and vehicle theft (listed as `VEHICLE - STOLEN`). Identity theft was excluded because it is regarded as a cyber or fraud offence. As a result, 7,629 incidents remain, of which 563 are in Hyderabad: 165 vehicle thefts, 140 burglaries, 138 robberies and 120 shoplifting cases. The numbers of rows per year are 1,699 for 2020, 1,642 for 2021, 1,646 for 2022, 1,666 for 2023 and 976 for 2024.

### 2.3 Cleaning

The dates were the main problem. Date of Occurrence is written month first (e.g., `01-13-2020`), whereas Date Reported and Time of Occurrence are written day first. When all of them were read with one format, thousands of dates failed to parse or had day and month swapped. Each column was therefore parsed with its own format, and strict parsing was used so that an error would be raised by a wrong format instead of bad rows being hidden. After this step, no case was found to occur after it was reported, and none was found to close before it was reported.

The Time of Occurrence column could not be trusted. Agreement with Date of Occurrence was found for only about 52 percent of its dates, and in 1,260 rows its clock time is later than the time at which the incident was reported. Date of Occurrence was therefore used as the only occurrence time, and the other column was dropped. Missing weapons were not filled in. Crime Domain was dropped because it is fixed for each crime type (burglary and shoplifting are Other Crime, robbery and vehicle theft are Violent Crime), so no information is added by it. Crime Code was dropped because dozens of different codes are used for each crime type. The year, the hour of occurrence and the number of days a case took to close were added. The cleaned file was saved as a CSV file.

### 2.4 Reliability of the Data

Several observations suggest that this dataset is generated and is not a copy of real police records. The six weapon types are spread almost evenly, every crime type is split about half and half between open and closed cases, the domain label is fixed per type (vehicle theft is labelled violent), and the occurrence times in the first rows are seen to rise by exactly one hour per row. This cannot be proven, since the source is not stated. The data are therefore used to show how the knowledge graph and the queries work, and the results should not be read as findings about real crime. Official figures are published by the NCRB in Crime in India [[2]](#references), which was not used here.

## 3. Tools and Their Selection

The cleaning and graph building were done in a Kaggle notebook with pandas and rdflib [[4]](#references), and the notebook will be put on GitHub. Protégé 5.6.9 [[5]](#references) with the HermiT reasoner was used for the ontology view and the DL queries, and Kumu [[6]](#references) was used for the graph picture. Because the SPARQL tab in Protégé 5.6.9 kept crashing or showing an empty pane, all SPARQL queries were run in the notebook with rdflib, and the DL queries were run in Protégé.

RDF was again chosen over a property graph database such as Neo4j. The data are small, the same file was to be opened in Protégé and queried with SPARQL, and no database server is needed.

## 4. Ontology Design

The namespace `https://example.org/crime/` with the prefix `cr` is used by the ontology. `Incident` is the main class, with one subclass for each crime type: `Burglary`, `Robbery`, `Shoplifting` and `VehicleTheft`. The other classes are `City` and `Weapon`. Every incident, city and weapon is represented as an individual. An incident is assigned the subclass of its type, and it is inferred by the reasoner that it is also an `Incident`. The properties are listed in Table I.

**Table I. Properties of the ontology**

| Property | Kind | Domain | Range |
|---|---|---|---|
| `cr:occurredIn` | object | Incident | City |
| `cr:usedWeapon` | object | Incident | Weapon |
| `cr:victimAge` | data | Incident | integer |
| `cr:victimGender` | data | Incident | string |
| `cr:policeDeployed` | data | Incident | integer |
| `cr:caseClosed` | data | Incident | boolean |
| `cr:reportedAt`, `cr:occurredAt`, `cr:closedAt` | data | Incident | dateTime |
| `cr:year`, `cr:hour`, `cr:daysToClose` | data | Incident | integer |

Two design choices are worth explaining. First, when the weapon is missing in the data, no `usedWeapon` statement is added. A missing value is not the same as no weapon, and because the open world assumption is used by an ontology, it cannot be concluded that no weapon was used. Second, two files were made. The full graph, which has 98,131 triples, is used for SPARQL in the notebook. The Hyderabad slice, which has 7,318 triples, is the file that is opened in Protégé, because the reasoner is much quicker on 563 incidents than on 7,629.

## 5. Defined Classes and DL Queries

Three defined classes were added in Protégé (Table II). An Equivalent To definition is given for each, and incidents are placed into the class automatically by the reasoner when they satisfy it.

**Table II. Defined classes**

| Class | Definition |
|---|---|
| `OpenCase` | `Incident and (caseClosed value false)` |
| `ArmedIncident` | `Incident and (usedWeapon some Weapon)` |
| `NightIncident` | `Incident and ((hour some xsd:integer[>= 22]) or (hour some xsd:integer[< 6]))` |

After HermiT was started, four DL queries were run on the Hyderabad file (Table III). For each one, the same number was computed with pandas from the cleaned data, so that the reasoner could be checked against an independent count.

**Table III. DL queries and their results**

| DL query | Protégé result | pandas check |
|---|---|---|
| `OpenCase` | 274 | 274 |
| `Robbery and ArmedIncident` | 115 | 115 |
| `Burglary and OpenCase and NightIncident` | 19 | 19 |
| `Incident and (daysToClose some xsd:integer[<= 30])` | 33 | 33 |

For all four queries, the number of instances returned by the reasoner is equal to the pandas count (Figs. 1–4).

![Fig. 1](images/fig1_open_case.png)
*Fig. 1. DL query `OpenCase`: 274 instances.*

![Fig. 2](images/fig2_armed_robbery.png)
*Fig. 2. DL query `Robbery and ArmedIncident`: 115 instances.*

![Fig. 3](images/fig3_open_night_burglary.png)
*Fig. 3. DL query `Burglary and OpenCase and NightIncident`: 19 instances.*

![Fig. 4](images/fig4_closed_in_30.png)
*Fig. 4. DL query `Incident and (daysToClose some xsd:integer[<= 30])`: 33 instances.*

## 6. SPARQL Queries

The SPARQL queries were run in the notebook on the full graph. The `cr` prefix is registered once by a small helper, and the result is returned as a table. The first query was compared with the same figure computed in pandas.

### 6.1 Check: Robberies per City

As a first test, robberies per city were counted with SPARQL and with pandas. Exact agreement between the two was found, so it is shown that no incident was lost when the data were put into the graph. The five cities with the most robberies were Delhi (280), Mumbai (207), Bangalore (167), Hyderabad (138) and Kolkata (125).

```sparql
SELECT ?city (COUNT(?i) AS ?n)
WHERE { ?i a cr:Robbery ;
  cr:occurredIn ?city . }
GROUP BY ?city ORDER BY DESC(?n) LIMIT 5
```

### 6.2 Robberies by Weapon

```sparql
SELECT ?weapon (COUNT(?incident) AS ?robberies)
WHERE { ?incident a cr:Robbery .
  ?incident cr:usedWeapon ?weapon . }
GROUP BY ?weapon ORDER BY DESC(?robberies)
```

Robberies are counted for each weapon. Because no `usedWeapon` statement is added when the weapon is missing, robberies without a recorded weapon are not included in the result.

### 6.3 Closure Rate per Crime Type

```sparql
SELECT ?type (COUNT(?i) AS ?total)
  (SUM(IF(?closed, 1, 0)) AS ?closed_cases)
WHERE { ?i a ?type .
  ?type rdfs:subClassOf cr:Incident .
  ?i cr:caseClosed ?closed . }
GROUP BY ?type
```

The type of each incident is found by the query through the class hierarchy, so the types do not have to be listed by hand. The closure rate, calculated in pandas, is the second column divided by the first. The results are given in Table IV: the lowest closure rate is found for burglary (0.482) and the highest for shoplifting (0.511).

**Table IV. Closure rate per crime type**

| Crime type | Total | Closed cases | Closure rate |
|---|---|---|---|
| Burglary | 1,980 | 954 | 0.482 |
| Robbery | 1,928 | 961 | 0.498 |
| Shoplifting | 1,859 | 950 | 0.511 |
| VehicleTheft | 1,862 | 935 | 0.502 |

### 6.4 Average Days to Close, per City

```sparql
SELECT ?city (AVG(?days) AS ?avg_days)
  (COUNT(?i) AS ?closed_cases)
WHERE { ?i cr:occurredIn ?city ;
  cr:daysToClose ?days . }
GROUP BY ?city ORDER BY ?avg_days
```

A `daysToClose` value is held only by closed cases, so open cases are dropped from the query automatically. The ten cities with the shortest average time to close are listed in Table V, and the shortest average is found for Faridabad (61.7 days).

**Table V. Ten cities with the shortest average time to close**

| City | Average days | Closed cases |
|---|---|---|
| Faridabad | 61.7 | 26 |
| Agra | 64.4 | 71 |
| Rajkot | 69.0 | 32 |
| Varanasi | 69.3 | 40 |
| Indore | 69.9 | 69 |
| Nagpur | 70.8 | 119 |
| Bhopal | 73.1 | 56 |
| Lucknow | 73.5 | 141 |
| Vasai | 73.8 | 29 |
| Nashik | 74.4 | 27 |

### 6.5 Night-Time Incidents per City

```sparql
SELECT ?city (COUNT(?i) AS ?night_incidents)
WHERE { ?i cr:occurredIn ?city ; cr:hour ?h .
  FILTER (?h >= 22 || ?h < 6) }
GROUP BY ?city HAVING (COUNT(?i) > 100)
ORDER BY DESC(?night_incidents)
```

Single incidents outside the night hours are removed by `FILTER`, and whole cities with 100 incidents or fewer are removed by `HAVING` after counting. More than 100 night incidents are recorded for eight cities (Table VI), and the highest count is found for Delhi (343).

**Table VI. Night-time incidents per city**

| City | Night incidents |
|---|---|
| Delhi | 343 |
| Mumbai | 271 |
| Bangalore | 241 |
| Hyderabad | 185 |
| Pune | 154 |
| Kolkata | 145 |
| Chennai | 140 |
| Ahmedabad | 123 |

## 7. Visualisation

The full graph has about 100,000 triples, which is too many to be drawn. For Kumu, a summary graph was built from the SPARQL results. Each city is connected to each crime type by a link that carries the number of incidents and the share of cases closed. In this way, 33 elements (29 cities and 4 crime types) are obtained. The elements and connections were exported as two CSV files and imported into Kumu. In the resulting map (Fig. 5), the cities are drawn with different shapes according to their incident volume (low, medium or high), and Hyderabad is highlighted as the focus.

![Fig. 5](images/fig5_kumu_graph.jpg)
*Fig. 5. Summary graph of the Hyderabad crime knowledge graph in Kumu (cities and crime types).*

## 8. Limitations

The main limitation is the data. The data are probably generated, so nothing about real crime is indicated by the counts and rates. No pickpocketing category, no offender information, and no information on where inside a city an incident happened is provided by the dataset. Only 29 cities are covered, and only up to July 2024. The counts are raw numbers and not rates per population, so a city with more incidents cannot necessarily be considered less safe. The Crime Domain label is a fixed value for each type, and vehicle theft is classed as a violent crime by it.

Only the structure that was defined is contained in the ontology, and an existing crime ontology is not reused. Protégé was used on the Hyderabad slice only, since the reasoner would be slow on all 7,629 incidents, and because the SPARQL tab of Protégé 5.6.9 did not work, SPARQL was run in the notebook instead.

## 9. Conclusion and Future Work

A flat crime table was turned into a knowledge graph that can be queried with SPARQL and reasoned over in Protégé, and it was confirmed that the SPARQL robbery counts and the DL query counts agree with independent pandas checks. As possible next steps, the cities could be linked to Wikidata, population figures could be added so that rates can be compared, and the cleaned counts could be compared with the official NCRB tables. A layer of synthetic offender records with face features could also be added to demonstrate attribute and similarity queries, if approval is given by the instructor. This layer was not built.

## References

1. "Indian Crimes Dataset," Kaggle. [Online]. Available: https://www.kaggle.com/datasets/sudhanvahg/indian-crimes-dataset
2. National Crime Records Bureau, "Crime in India." [Online]. Available: https://ncrb.gov.in
3. "CCTNS Citizen Portal (Digital Police Citizen Services)." [Online]. Available: https://www.digitalpolicecitizenservices.gov.in
4. "rdflib documentation." [Online]. Available: https://rdflib.readthedocs.io
5. "Protégé." [Online]. Available: https://protege.stanford.edu
6. "Kumu." [Online]. Available: https://kumu.io
