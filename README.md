# Provider Shortage Areas

# Introduction to the Data

The Area Health Resources Files (AHRF), maintained by the Health Resources and Services Administration (HRSA), provide one of the most comprehensive sources of health workforce, facility, and population data in the United States. With more than 6,000 variables spanning every county, as well as aggregated state and national levels, AHRF integrates data from over 60 sources. The dataset captures information about health professions, health facilities, population characteristics, economics, training programs, and measures of health resource scarcity. It is frequently used by researchers, policymakers, and planners to examine the structure and equity of the U.S. health care delivery system.

For this analysis, the focus is on provider availability; specifically, the distribution of physicians and physician assistants (PAs) across states relative to population size. The aim is to identify areas with potential workforce shortages, where additional support such as locum tenens providers may be most critical.

# Step 1: Reading in the Data

We began by importing the 2024 AHRF state-level file into R. This dataset includes variables for total active physicians, physician assistants, and population estimates, which serve as the foundation for calculating provider-to-population ratios.

<pre lang="markdown"> 
```r 
file_path <- "/Users/Alisha/Desktop/ahrfsn2024.csv"
AHRF <- read_csv(file_path)
``` </pre>

# Step 2: Selecting Key Workforce and Population Fields

From the broader dataset, only the fields necessary for this study were extracted:
- Total Physicians (phys_wkforc_22)
- Total Physician Assistants (pa_22)
- Total Population (popn_pums_22)
- State Identifiers (fips_st, st_abbrev)

This subset allowed for a focused examination of supply relative to demand.

# Step 3: Calculating Provider-to-Population Ratios

To make workforce availability comparable across states, physician and PA counts were normalized by population size, producing per-100,000 ratios.

- Physicians per 100k = (Total Physicians ÷ Population) × 100,000
- PAs per 100k = (Total PAs ÷ Population) × 100,000

Benchmarks were then applied to flag potential shortages:
- Fewer than 200 physicians per 100k → High Physician Shortage
- Fewer than 50 PAs per 100k → High PA Shortage

<pre lang="markdown"> 
```r 
ahrf_phys <- ahrf_phys %>%
  mutate(
    physicians_per_100k = (phys_wkforc_22 / popn_pums_22) * 100000,
    pas_per_100k = (pa_22 / popn_pums_22) * 100000,
    shortage_flag = ifelse(physicians_per_100k < 200, "High Shortage", "Adequate")
  )
``` </pre>

# Step 4: Visualizing Physician Availability

A state-by-state bar chart illustrates the distribution of physicians per 100k. States with fewer than 200 per 100k are clearly flagged as high shortage areas, highlighting regional imbalances in workforce capacity.

<pre lang="markdown"> 
```r 
ggplot(ahrf_phys, aes(x = reorder(st_abbrev, physicians_per_100k),
                      y = physicians_per_100k,
                      fill = shortage_flag)) +
  geom_col() +
  coord_flip() +
  labs(
    title = "Physicians per 100k Population by State (2022)",
    x = "State",
    y = "Physicians per 100,000"
  ) +
  theme_minimal()
``` </pre>

# Step 5: Assessing Physician Assistant Availability

The same approach was applied to physician assistants, using 50 per 100k as a threshold for shortage designation. This step recognizes the complementary role of PAs in expanding access to care, especially in states with limited physician availability.

<pre lang="markdown"> 
```r 
ahrf_pa <- ahrf_pa %>%
  mutate(
    pas_per_100k = (pa_22 / popn_pums_22) * 100000,
    shortage_flag = ifelse(pas_per_100k < 50, "High Shortage", "Adequate")
  )
``` </pre>


# Step 6: Combining Physicians and PAs into a Composite Measure

To identify states with the greatest overall workforce needs, physician and PA shortages were combined into a single shortage score:

- Score = 2 → Shortages in both physicians and PAs (Very High Need)
- Score = 1 → Shortage in one category (Moderate Need)
- Score = 0 → Adequate supply in both (Lower Need)

This composite measure highlights states most likely to require supplemental provider support (e.g., locums).

<pre lang="markdown"> 
```r 
locums_priority <- ahrf_combined %>%
  arrange(desc(shortage_score), physicians_per_100k) %>%
  mutate(predicted_locums_need = case_when(
    shortage_score == 2 ~ "Very High",
    shortage_score == 1 ~ "Moderate",
    TRUE ~ "Lower"
  ))
``` </pre>


# Step 7: Ranking States by Locum Tenens Priority

The final output ranks states by their shortage score and workforce density. States with fewer than 200 physicians per 100k and fewer than 50 PAs per 100k rise to the top as “Very High” predicted need. This ranking offers a strategic lens for organizations planning workforce interventions, residency program expansions, or locum tenens deployments.



<img width="609" height="535" alt="704006bf-e389-43db-9b02-1a5a91e30f6f" src="https://github.com/user-attachments/assets/bdac80d5-69d1-4873-b71d-ff578561cd9b" />

<img width="609" height="535" alt="60966b42-4449-4523-9dfb-2fec91ab6659" src="https://github.com/user-attachments/assets/37fe81b2-e374-40e1-9f99-c44667fd694f" />
























