# Commercial & Passenger Airplane Safety Analysis

## Business problem
An airline/aircraft insurer wants to know which airplane makes/models show low rates of total destruction and serious/fatal injury, and which conditions drive severity. Data: NTSB accident records, 1948-2023. Filters applied: **1983 onward** (40-year model lifetime), **professional builds only**, **airplanes only**. Separate recommendations are given for **small** and **large** aircraft.

**Caveat:** the data contains only accidents (no flight hours). All rates are *given an accident*, not the overall chance of an accident.

## Notebooks
- `Aviation_Accident_Cleaning.ipynb`: loading, cleaning, measure creation, small/large split
- `Aviation_Accident_Data_Analysis.ipynb`: EDA, recommendations, risk factors, statistical tests

## Key findings

### Small aircraft (models with at least 50 accidents)
Lowest-severity models are mostly single-engine Cessna and Piper designs: **Piper PA-18, Cessna 172RG, Cessna 180, Cessna 172P, Cessna 170**. Their serious/fatal rates are roughly 14-15%, versus a small-aircraft average of 33.5%.

![Small aircraft](images/small_top10.png)

### Large aircraft (families with at least 15 accidents)
**Bombardier CL-600, Embraer EMB-145, Boeing 757** and **Airbus A321** show low severity; the CL-600, EMB-145 and 757 had no destroyed aircraft in the sample. **Boeing 737** has the largest sample (n = 341) and sits slightly below the large-aircraft average.

![Large aircraft](images/large_top10.png)

## Factors affecting severity
1. **Weather.** Instrument conditions (IMC) are far more severe than visual conditions (VMC). For small aircraft, 71% of IMC accidents are serious/fatal versus 29% in VMC (chi-square p < 0.001; also significant for large aircraft).

![Weather](images/weather.png)

2. **Number of engines (small aircraft).** Twin-engine accidents have higher destruction and serious/fatal rates than single-engine ones (p < 0.001). This is confounded by aircraft size, speed and mission.

![Engines](images/engines.png)

3. **Phase of flight (small aircraft, limited data).** Maneuvering, climb and descent accidents are most severe; landing and taxi are least.

## Method notes
- Sample thresholds: n >= 50 (small models), n >= 15 (large families), because percentages from small samples are unreliable.
- Size is an approximation (Part 121/129 operations, Boeing 7-series, or Airbus/MD/Embraer/Fokker/Bombardier jets = Large) because seat counts are not recorded.
- Phase of flight is missing for most post-1983 records.
