# Hyderabad Crime


## The data

### Source

The data is the Indian Crimes Dataset on Kaggle (https://www.kaggle.com/datasets/sudhanvahg/indian-crimes-dataset). It has 40,160 rows and 14 columns: report number, date reported, date of occurrence, time of occurrence, city, crime code, crime description, victim age, victim gender, weapon used, crime domain, police deployed, case closed and date case closed. The Kaggle page describes it as crime data for 2023, but the dates in the file run from 1 January 2020 to 31 July 2024, so 2024 is only a partial year. The page does not say where the rows come from. [Add the dataset licence if you checked it.]

The data has no information about offenders, no faces, and no type of place such as a bus stand or a market. Person level offender photos in India appear only as public alerts through official channels, for example the Proclaimed Offenders section of the CCTNS citizen portal, and are not open data. For that reason I did not try to build an offender or face layer from real records.

### Scope

The dataset has 21 crime categories. There is no pickpocketing category, so the original idea could not be followed exactly. I kept four property crimes: burglary, robbery, shoplifting and vehicle theft (listed as VEHICLE - STOLEN). I left out identity theft because it is a cyber or fraud offence. This leaves 7,629 incidents, of which 563 are in Hyderabad: 165 vehicle thefts, 140 burglaries, 138 robberies and 120 shoplifting cases. The rows per year are 1,699 for 2020, 1,642 for 2021, 1,646 for 2022, 1,666 for 2023 and 976 for 2024.

### Cleaning

The dates were the main problem. Date of Occurrence is written month first (for example 01-13-2020), while Date Reported and Time of Occurrence are written day first. Reading them all with one format made thousands of dates fail or swap day and month. I parsed each column with its own format, with strict parsing, so that a wrong format would raise an error instead of hiding bad rows. After this no case occurs after it was reported and none closes before it was reported.

The Time of Occurrence column could not be trusted. Only about 52 percent of its dates agree with the Date of Occurrence column, and in 1,260 rows its clock time is later than the time the incident was reported. I used Date of Occurrence as the only occurrence time and dropped the other column. Missing weapons were not filled in. Crime Domain was dropped because it is fixed for each crime type (burglary and shoplifting are Other Crime, robbery and vehicle theft are Violent Crime), so it adds nothing. Crime Code was dropped because each crime type has dozens of different codes. I added the year, the hour of occurrence and the days a case took to close. The cleaned file was saved as a CSV.


## Tools 
The cleaning and graph building were done in a Kaggle notebook with pandas and rdflib. I used Protégé 5.6.9 with the HermiT reasoner for the ontology view and the DL queries, and Kumu for the graph picture. The SPARQL tab in Protégé 5.6.9 kept crashing or showing an empty pane, so all SPARQL queries were run in the notebook with rdflib, and the DL queries were run in Protégé.

I chose RDF over a property graph database such as Neo4j as the data is small.

## Ontology design

The ontology uses the namespace `https://example.org/crime/` with the prefix `cr`. Incident is the main class, with one subclass for each crime type: Burglary, Robbery, Shoplifting and VehicleTheft. The other classes are City and Weapon. Every incident, city and weapon is an individual. An incident is given the subclass of its type, and the reasoner infers that it is also an Incident.

| Property | Kind | Domain | Range |
|---|---|---|---|
| cr:occurredIn | object | Incident | City |
| cr:usedWeapon | object | Incident | Weapon |
| cr:victimAge | data | Incident | integer |
| cr:victimGender | data | Incident | string |
| cr:policeDeployed | data | Incident | integer |
| cr:caseClosed | data | Incident | boolean |
| cr:reportedAt, cr:occurredAt, cr:closedAt | data | Incident | dateTime |
| cr:year, cr:hour, cr:daysToClose | data | Incident | integer |

Two design choices are worth explaining. First, when the weapon is missing in the data I did not add a usedWeapon statement at all. A missing value is not the same as no weapon, and an ontology uses the open world assumption, so it cannot conclude that no weapon was used. Second, I made two files. The full graph has 98,131 triples and is used for SPARQL in the notebook. The Hyderabad slice has 7,318 triples and is the file opened in Protégé, because the reasoner is much quicker on 563 incidents than on 7,629.

## Defined classes and DL queries

I added three defined classes in Protégé. Each has an Equivalent To definition, and the reasoner places incidents into the class on its own when they satisfy it.

| Class | Definition |
|---|---|
| OpenCase | Incident and (caseClosed value false) |
| ArmedIncident | Incident and (usedWeapon some Weapon) |
| NightIncident | Incident and ((hour some xsd:integer[>= 22]) or (hour some xsd:integer[< 6])) |

After starting HermiT I ran four DL queries on the Hyderabad file. For each one I computed the same number with pandas from the cleaned data, to check the reasoner against an independent count.

| DL query | Protégé result | pandas check |
|---|---|---|
| OpenCase | [[count]] | [[count]] |
| Robbery and ArmedIncident | [[count]] | [[count]] |
| Burglary and OpenCase and NightIncident | [[count]] | [[count]] |
| Incident and (daysToClose some xsd:integer[<= 30]) | [[count]] | [[count]] |

<!--
## 6. SPARQL queries

The SPARQL queries were run in the notebook on the full graph. A small helper registers the `cr` prefix once and returns the result as a table. Each result was compared with the same figure computed in pandas.

### 6.1robberies per city

The first test was to count robberies per city with SPARQL and with pandas. The two agreed exactly, so no incident was lost when the data went into the graph. The five cities with the most robberies were Delhi 280, Mumbai 207, Bangalore 167, Hyderabad 138 and Kolkata 125.

```
SELECT ?city (COUNT(?i) AS ?n) WHERE { ?i a cr:Robbery ; cr:occurredIn ?city . }
GROUP BY ?city ORDER BY DESC(?n) LIMIT 5
```

### 6.2 Robberies by weapon

```
SELECT ?weapon (COUNT(?incident) AS ?robberies)
WHERE { ?incident a cr:Robbery . ?incident cr:usedWeapon ?weapon . }
GROUP BY ?weapon ORDER BY DESC(?robberies)
```

[Paste the result table. Say whether it matches the pandas count for each weapon. The only difference should be the None or unknown row that pandas shows.]

### 6.3 Closure rate per crime type

```
SELECT ?type (COUNT(?i) AS ?total) (SUM(IF(?closed, 1, 0)) AS ?closed_cases)
WHERE { ?i a ?type . ?type rdfs:subClassOf cr:Incident . ?i cr:caseClosed ?closed . }
GROUP BY ?type
```

<!--The query finds each incident's type through the class hierarchy, so the types are not listed by hand. The closure rate is the second column divided by the first, calculated in pandas. [Paste the four rates and the pandas check.]

### 6.4 Average days to close, per city

```
SELECT ?city (AVG(?days) AS ?avg_days) (COUNT(?i) AS ?closed_cases)
WHERE { ?i cr:occurredIn ?city ; cr:daysToClose ?days . }
GROUP BY ?city ORDER BY ?avg_days
```

Only closed cases have a daysToClose value, so open cases drop out of the query by themselves. [Paste the fastest and slowest cities and say whether they match pandas.]

### 6.5 Night time incidents per city

```
SELECT ?city (COUNT(?i) AS ?night_incidents)
WHERE { ?i cr:occurredIn ?city ; cr:hour ?h . FILTER (?h >= 22 || ?h < 6) }
GROUP BY ?city HAVING (COUNT(?i) > 100) ORDER BY DESC(?night_incidents)
```

FILTER removes single incidents outside the night hours, and HAVING removes whole cities with 100 incidents or fewer after counting. [Paste the top cities and the pandas check.]

## 7. Visualisation

The full graph has about 100,000 triples, which is too many to draw. For Kumu I used the SPARQL results to build a summary graph. Each city is connected to each crime type by a link carrying the number of incidents and the share of cases closed, and each crime type is connected to the weapons used in it with the count. This gives 39 elements (29 cities, 4 crime types and 6 weapons) and at most 140 links. The elements and connections were exported as two CSV files and imported into Kumu, coloured by type.

*[Insert screenshot: Kumu map]*

*Figure 9: Summary graph in Kumu (cities, crime types and weapons).*

## 8. Limitations

The main limitation is the data. It is probably generated, so the counts and rates say nothing about real crime. It has no pickpocketing category, no offender information, and no information on where inside a city an incident happened. It covers 29 cities and only up to July 2024. The counts are raw numbers, not rates per population, so a city with more incidents is not necessarily less safe. The Crime Domain label is a fixed value for each type, and calls vehicle theft a violent crime.

The ontology has only the structure I defined and does not reuse an existing crime ontology. Protégé was used on the Hyderabad slice only, since the reasoner would be slow on all 7,629 incidents, and the SPARQL tab of Protégé 5.6.9 did not work, so SPARQL was run in the notebook instead.

## 9. Conclusion and future work

The project turns a flat crime table into a knowledge graph that can be queried with SPARQL and reasoned over in Protégé, and the SPARQL counts agree with an independent pandas check. Possible next steps are to link the cities to Wikidata, to add population figures so that rates can be compared, and to compare the cleaned counts with the official NCRB tables. A layer of synthetic offender records with face features could also be added to demonstrate attribute and similarity queries, if my instructor approves it. I did not build this layer.

## References

1. Indian Crimes Dataset, Kaggle. https://www.kaggle.com/datasets/sudhanvahg/indian-crimes-dataset
2. National Crime Records Bureau, Crime in India. https://ncrb.gov.in
3. CCTNS Citizen Portal (Digital Police Citizen Services). https://www.digitalpolicecitizenservices.gov.in
4. rdflib documentation. https://rdflib.readthedocs.io
5. Protégé. https://protege.stanford.edu
6. Kumu. https://kumu.io
-->
