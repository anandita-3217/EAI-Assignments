<!-- # AI-Based Travel Planner: Hyderabad (Knowledge Graph)

## Overview
A knowledge-graph travel planner for Hyderabad. It reuses the W3C Wine ontology, adds a custom Hyderabad food and attractions ontology, and pairs each dish with suitable wines using properties of the reused ontology.

## Tools
- Python 3 in Google Colab
- rdflib (RDF graph, parsing, triples)
- Protégé (ontology inspection)

## Knowledge sources
- **Reused:** W3C Wine ontology (`https://www.w3.org/TR/owl-guide/wine.rdf`), 1839 triples, 74 classes. Properties used for pairing: `hasSugar` (Dry, OffDry, Sweet), `hasBody` (Light, Medium, Full), `hasFlavor` (Delicate, Moderate, Strong).
- **Custom:** namespace `https://example.org/hydfood/` (prefix `hf`), containing the food and attraction data below.

## Ontology design (custom layer)
Classes: `hf:City`, `hf:Dish`, `hf:Attraction`

| Property | Domain | Value |
|---|---|---|
| `hf:hasAttraction` | City | Attraction |
| `hf:diet` | Dish | vegan / vegetarian / non-vegetarian |
| `hf:spiceLevel` | Dish | mild / medium / hot |
| `hf:richness` | Dish | light / rich |
| `hf:fee` | Attraction | entry fee (INR) |
| `hf:hours` | Attraction | visit duration (hours) |
| `hf:interest` | Attraction | interest tag |
| `hf:closedOn` | Attraction | weekly closing day |
| `hf:note` | Attraction | opening times and visitor notes |

## Data
**Dishes (6):** Hyderabadi Biryani, Vegetable Biryani, Mirchi ka Salan, Haleem, Double ka Meetha, Irani Chai.

**Attractions (10):** Birla Mandir, Chowmahalla Palace, Charminar, Mecca Masjid and Laad Bazaar, Salar Jung Museum, Nizam Jubilee Pavilion, Nehru Zoo, Golconda Fort, Qutub Shahi Tombs, IMAX Road Khairtabad (terminating point).
Fees, hours and timings were collected manually from public sources (as of December 2026) and may change.

## Wine pairing logic
Each dish's (spice level, richness) maps to the wine sugar and body that suit it:

| Spice | Richness | Wine sugar | Wine body |
|---|---|---|---|
| hot | rich or light | OffDry, Sweet | Light, Medium |
| medium | rich | Dry, OffDry | Medium, Full |
| medium | light | Dry, OffDry | Light, Medium |
| mild | rich | Sweet | any |
| mild | light | Dry, OffDry | Light |

Every wine in the ontology that has sugar and body (39 wines) gets a score:
`score = 2 × (sugar matches) + (body matches) + (flavor matches)`
Sugar counts double because it matters most for heat and dessert pairing. Flavor targets are Delicate or Moderate for light dishes, and Moderate or Strong for rich dishes. The top 3 wines are returned per dish. Ties are broken alphabetically. Irani Chai gets "Non-alcoholic beverage" by design.

## Results
- Hyderabadi Biryani: Corbans Dry White Riesling, Ventana Chenin Blanc, Schloss Rothermel Trockenbeerenauslese Riesling
- Vegetable Biryani: Bancroft Chardonnay, Congress Springs Semillon, Corbans Dry White Riesling
- Mirchi ka Salan: Corbans Dry White Riesling, Ventana Chenin Blanc, Whitehall Lane Primavera
- Haleem: Bancroft Chardonnay, Congress Springs Semillon, Corbans Dry White Riesling
- Double ka Meetha: Schloss Rothermel Trockenbeerenauslese Riesling, Schloss Volrad Trockenbeerenauslese Riesling, Whitehall Lane Primavera
- Irani Chai: Non-alcoholic beverage

## How to run
1. Open the notebook in Google Colab.
2. Runtime, then Run all.
3. Expected checkpoints: 1839 triples (wine ontology), 1864 (after dishes), 39 wines with sugar and body, 1942 (after attractions).

## Known limitations
- Medium and rich dishes (Vegetable Biryani and Haleem) get identical pairings, because the rule uses only spice and richness.
- The rule cannot distinguish mildly sweet from very sweet wines, so a hot dish can be matched with a dessert-style Riesling.-->
# AI-Based Travel Planner: Hyderabad (Knowledge Graph)

## Overview
A knowledge-graph travel planner for Hyderabad. It reuses the W3C Wine ontology, adds a custom Hyderabad food and attractions ontology, pairs dishes with wines using properties of the reused ontology, estimates trip costs, and builds a day-by-day itinerary within a budget.

## Tools
- Python 3 in Google Colab
- rdflib (RDF graph, parsing, SPARQL)
- networkx and matplotlib (graph drawing)
- Gephi and Protégé (visualisation and ontology inspection, via exported files)

## Knowledge sources
- **Reused:** W3C Wine ontology (`https://www.w3.org/TR/owl-guide/wine.rdf`), 1839 triples, 74 classes. Properties used for pairing: `hasSugar` (Dry, OffDry, Sweet), `hasBody` (Light, Medium, Full), `hasFlavor` (Delicate, Moderate, Strong).
- **Custom:** namespace `https://example.org/hydfood/` (prefix `hf`).
- **Attraction data:** Telangana Tourism Development Corporation, Hyderabad City Tour, with fees and timings collected manually from public sources (as of December 2026).

## Ontology design (custom layer)
Classes: `hf:City`, `hf:Dish`, `hf:Attraction`

| Property | Domain | Value |
|---|---|---|
| `hf:hasAttraction` | City | Attraction |
| `hf:pairsWith` | Dish | wine:Wine (reused ontology) |
| `hf:diet` | Dish | vegan / vegetarian / non-vegetarian |
| `hf:spiceLevel` | Dish | mild / medium / hot |
| `hf:richness` | Dish | light / rich |
| `hf:fee` | Attraction | entry fee (INR) |
| `hf:hours` | Attraction | visit duration (hours) |
| `hf:interest` | Attraction | interest tag |
| `hf:closedOn` | Attraction | weekly closing day |
| `hf:note` | Attraction | opening times and visitor notes |

## Data
**Dishes (6):** Hyderabadi Biryani, Vegetable Biryani, Mirchi ka Salan, Haleem, Double ka Meetha, Irani Chai.

**Attractions (10):** Birla Mandir, Chowmahalla Palace, Charminar, Mecca Masjid and Laad Bazaar, Salar Jung Museum, Nizam Jubilee Pavilion, Nehru Zoo, Golconda Fort, Qutub Shahi Tombs, IMAX Road Khairtabad (terminating point).

## Wine pairing logic
Each dish's (spice level, richness) maps to the wine sugar and body that suit it:

| Spice | Richness | Wine sugar | Wine body |
|---|---|---|---|
| hot | rich or light | OffDry, Sweet | Light, Medium |
| medium | rich | Dry, OffDry | Medium, Full |
| medium | light | Dry, OffDry | Light, Medium |
| mild | rich | Sweet | any |
| mild | light | Dry, OffDry | Light |

Every wine in the ontology that has sugar and body (39 wines) is scored:
`score = 2 × (sugar matches) + (body matches) + (flavor matches)`
Sugar counts double because it matters most for heat and dessert pairing. Flavor targets are Delicate or Moderate for light dishes, and Moderate or Strong for rich dishes. The top 3 wines per dish are stored in the graph as `hf:pairsWith` (15 pairings). Ties are broken alphabetically. Irani Chai gets "Non-alcoholic beverage" by design.

## SPARQL query
`attractions_for(interest)` returns each matching attraction with its fee, hours, and closing day, cheapest first:
```
SELECT ?place ?fee ?hours ?closed
WHERE {
    hf:Hyderabad hf:hasAttraction ?place .
    ?place hf:interest "<interest>" ; hf:fee ?fee ; hf:hours ?hours .
    OPTIONAL { ?place hf:closedOn ?closed }
}
ORDER BY ?fee
```
The namespace is passed with `initNs={"hf": HF}`, so the URI is defined in one place.

## Cost assessment
`assess_cost(days, attraction_names, tier, people)` adds daily living costs to the entry fees read from the graph. Accommodation is charged for `days - 1` nights.

| Tier (INR per person) | Lodging per night | Meals per day | Local transport per day |
|---|---|---|---|
| budget | 850 | 450 | 300 |
| standard | 2250 | 850 | 650 |

Example, 2 days, Charminar + Golconda Fort + Salar Jung Museum: budget total 2500, standard total 5400.

## Itinerary planner
`plan_trip(days, budget, interests, start_day, tier, people)` builds a personalised plan with a greedy algorithm:
1. Subtract the fixed living costs from the budget (returns "Insufficient budget" if they exceed it).
2. Rank attractions that match the interests: most matching interests first, then lowest fee.
3. Add each attraction to the open day with the fewest hours so far, skipping attractions that are closed that weekday, would exceed 6 hours that day, or would break the budget.
4. Exclude zero-hour end points (IMAX Road).

Example: 2 days from Saturday, INR 3000, budget tier, history + architecture gives two 6-hour days and a total of INR 2695.

## How to run
1. Open the notebook in Google Colab.
2. Runtime, then Run all.
3. Expected checkpoints: 1839 triples (wine ontology), 1864 (after dishes), 39 wines with sugar and body, 1942 (after attractions), 1960 (after pairings).

## Exports
- `hyderabad_travel.owl`: ontology and data for Protégé.
- `hyderabad_kg.gexf`, `kumu_elements.csv`, `kumu_connections.csv`: graph exports for Gephi and Kumu.

## Known limitations
- Vegetable Biryani and Haleem get identical pairings, because the rule uses only spice and richness.
- The rule cannot distinguish mildly sweet from very sweet wines, so a hot dish can be matched with a dessert-style Riesling.
- The greedy planner can miss the best combination of attractions, and it ignores travel time between places.
- Fees exclude extras such as camera charges and zoo safaris. Fees, hours, and cost tiers are manually collected and can go out of date.
- Only 39 wines in the reused ontology carry both sugar and body.
- Fees and hours are manually collected and can go out of date.
- Only 39 wines in the reused ontology carry both sugar and body.
