# FALL2026TIDYVERSE

Student Tidyverse Vignettes — DATA 607, Fall 2026

- **TIDYVERSE CREATE (Assignment 1) due: 15-Nov-2026**
- **TIDYVERSE EXTEND (Assignment 2) due: 06-Dec-2026**

## The two assignments

1.  **Initial vignette (TIDYVERSE CREATE).** Write a `.qmd` file that demonstrates one or more R / tidyverse functions with a worked example. Add it to this repo with a pull request, and fill in the **Initial** line of your own block in the roster below.
2.  **Revision / addition (TIDYVERSE EXTEND).** Pick a *different* classmate's vignette that has already been merged, and improve it: add a second example, an enhancement, or a correction. Submit it as a pull request, and fill in the **Revision/Addition** line of your own block.

You are not a collaborator on this repo, so every change arrives as a pull request from your fork. The instructor merges pull requests; you do not merge your own.

## Rules that keep 45 people from colliding

- **Edit only your own block in this README.** Replace the `_TBD_` after the colon on your two lines. Do not add, delete, or reorder any other lines.
- **Sync your fork with this repo right before opening each pull request** (GitHub: *Sync fork* button on your fork, then `git pull` locally). Stale forks cause merge conflicts in this README.
- **Vignettes live in `vignettes/`** and are named `firstname_lastinitial_topic.qmd`, for example `vignettes/andre_t_pivot_longer.qmd`. Lowercase, underscores, no spaces.
- **Commit only the `.qmd` file.** Do not commit rendered `.html` or `.pdf` (they are gitignored) and do not commit data files. Use a built-in R dataset or read a public URL inside the document.
- **Assignment 2 edits the classmate's existing file in place.** Do not create a new file or rename theirs. Choose a vignette that nobody has revised yet; check the roster before you start.
- **A revision pull request touches two things only:** the classmate's `.qmd` and the Revision/Addition line of *your* block.

## How to submit (both assignments)

1.  **Fork** this repo on GitHub (once; reuse the same fork for both assignments).
2.  **Clone** your fork: `git clone https://github.com/<your-username>/FALL2026TIDYVERSE.git`
3.  **Sync** your fork with upstream (see above) and `git pull` so your local copy matches.
4.  **Add or edit** the vignette, and update your block in `README.md`.
5.  **Commit** and **push** to your fork: `git push`
6.  **Open a pull request** from your fork to `acatlin/FALL2026TIDYVERSE` `main`. Title it:
    - Assignment 1: `Initial: Andre T`
    - Assignment 2: `Revision: Andre T edits Benjamin B`
7.  **Assignment 2 only:** once the pull request exists, copy its URL into your Revision/Addition line, commit, and push again. The open pull request picks up the new commit automatically.

## What a finished block looks like

``` markdown
### Andre T
Initial Description and Link: `pivot_longer()` and `pivot_wider()` on the `billboard` dataset — [andre_t_pivot_longer.qmd](vignettes/andre_t_pivot_longer.qmd)

Revision/Addition Description and Link: Added a `separate_wider_delim()` example to Benjamin B's stringr vignette — [PR #37](https://github.com/acatlin/FALL2026TIDYVERSE/pull/37)
```

------------------------------------------------------------------------

## Roster

### Anastasiia G

Initial Description and Link: Demonstrates dplyr, tidyr, and ggplot2 using international tourism data — [anastasiia_g_tourism.qmd](vignettes/anastasiia_g_tourism.qmd)

Revision/Addition Description and Link: Extended Esra D's ultramarathon vignette by comparing median pace across age, gender, and experience groups using dplyr and ggplot2 — [PR #41](https://github.com/acatlin/FALL2026TIDYVERSE/pull/41)

### Akash S
Initial Description and Link: Demonstrates dplyr and ggplot2 by comparing city and highway fuel economy using the mpg dataset — [akash_s_mpg.qmd](vignettes/akash_s_mpg.qmd)

Revision/Addition Description and Link: Extended Akash Sourav's fuel economy analysis by comparing 1999 and 2008 MPG trends, estimating annual gasoline expenses, analyzing driving scenarios, and performing gasoline price sensitivity analysis using additional TidyVerse functions, including `pivot_wider()`, `pivot_longer()`, `across()`, `case_when()`, and `crossing()`. PR link pending.


### Andy C

Initial Description and Link: *TBD*

Revision/Addition Description and Link: *TBD*

### Aniss S

Initial Description and Link: lubridate date handling (`make_date()`, `ymd()`, `wday()`, `floor_date()`, `days_in_month()`, `weeks()`, `%m+%`) on FiveThirtyEight's daily US births data, ending with the Friday the 13th effect — [aniss_s_lubridate_births.qmd](vignettes/aniss_s_lubridate_births.qmd)

Revision/Addition Description and Link: Extended Anastasiia G's tourism vignette with the full 2019–2024 recovery path: indexing each country to 2019 with `group_by()` + `mutate()`, small-multiple line charts with `facet_wrap()`, lowest and recovery years with `slice_min(by = )`, and `left_join()` to keep countries not yet recovered — [PR #45](https://github.com/acatlin/FALL2026TIDYVERSE/pull/45)

### Arauca M

Initial Description and Link: *TBD*

Revision/Addition Description and Link: *TBD*

### Bikash B

Initial Description and Link: Initial Description and Link: Explores income, poverty, and commuting patterns across New York City using dplyr and ggplot2 — [bikash_b_income_poverty_NYC.qmd](vignettes/bikash_b_income_poverty_NYC.qmd)

Revision/Addition Description and Link: Extended Supriya P.'s Bad Drivers vignette with if_any(), if_all(), case_when(), grouped summaries, and a premium-category boxplot. Pull Request: To be added.

### Cecilia D

Initial Description and Link: dplyr to explore USDA maple syrup yield data — [cecilia_d_maple_syrup.qmd](vignettes/cecilia_d_maple_syrup.qmd)

Revision/Addition Description and Link: *TBD*

### Chanice M

Initial Description and Link: Exploring diamond prices using dplyr and ggplot2, including grouping, summarization, and visualization by cut and carat size — [chanice_m_diamond_prices.qmd](vignettes/chanice_m_diamond_prices.qmd)

Revision/Addition Description and Link: Extended Daanish R's college-majors vignette with graduate-weighted pay comparisons, `pivot_longer()` visualizations, and pooled unemployment rates — [PR #43](https://github.com/acatlin/FALL2026TIDYVERSE/pull/43)

### Christine L

Initial Description and Link: *TBD*

Revision/Addition Description and Link: *TBD*

### Daanish R

Initial Description and Link: Exploring College Majors: [daanish_r_collegemajors.qmd](https://github.com/daanishrasheed/FALL2026TIDYVERSE/blob/main/vignettes/daanish_r_collegemajors.qmd){.uri}

Revision/Addition Description and Link: *TBD*

### David O

Initial Description and Link: *TBD*

Revision/Addition Description and Link: *TBD*

### Diana T

Initial Description and Link: *TBD*

Revision/Addition Description and Link: *TBD*

### Dillon L
Initial Description and Link: Exploring N64 genres with filter(), count(), and arrange() — [dillon_l_n64_genres.qmd](vignettes/dillon_l_n64_genres.qmd)

Revision/Addition Description and Link: Added a 1999 vs 2008 comparison (grouping by two variables, `pivot_wider()`, dumbbell chart) and a city vs highway breakdown (`pivot_longer()`, `facet_wrap()`) to Muntasir M's fuel efficiency vignette — [PR #46](https://github.com/acatlin/FALL2026TIDYVERSE/pull/46)

### Dylan D

Initial Description and Link: *TBD*

Revision/Addition Description and Link: *TBD*

### Edgarlyn G

Initial Description and Link: *TBD*

Revision/Addition Description and Link: *TBD*

### Ellie W

Initial Description and Link: Exploring Electricity Mix Data with Tidyverse [ellie_w_tidyr_energy_mix.qmd](vignettes/ellie_w_tidyr_energy_mix.qmd)

Revision/Addition Description and Link: https://github.com/acatlin/FALL2026TIDYVERSE/pull/32

### Enrique D

Initial Description and Link: *TBD*

Revision/Addition Description and Link: I have tried add a few lines in Jocelyn's qmd file. Just in case I have also uploaded a new file with her code and what I have added

### Esra D
Initial Description and Link: `left_join()` and `case_when()` from dplyr on ultramarathon race data — [esra_d_ultra_running_age.qmd](https://github.com/acatlin/FALL2026TIDYVERSE/blob/main/vignettes/esra_d_ultra_running_age.qmd)

Revision/Addition Description and Link: Extended Akash S's mpg vignette by looking inside each vehicle class: within-class spread (`sd()`, `geom_boxplot()`), best and worst configuration per class (`slice_max()`, `slice_min()`, `bind_rows()`), and whether SUVs/pickups ever match compact cars (`filter()`, `pull()`) — [PR #47](https://github.com/acatlin/FALL2026TIDYVERSE/pull/47)

### Gamze B

Initial Description and Link: *TBD*

Revision/Addition Description and Link: *TBD*

### Jocelyn S

Initial Description and Link: Data Science: Into the Tidyverse. An exploration of the tidyverse using Marvel Comic Data. [Jocelyn_S_IntoTheTidyverse.qmd](vignettes/Jocelyn_S_IntoTheTidyverse.qmd)

Revision/Addition Description and Link: I extended Chanice's original work by adding a comparison of diamonds of similar carat, clarity and color with filter() [chanice_m_diamond_prices.qmd](https://github.com/acatlin/FALL2026TIDYVERSE/blob/main/vignettes/chanice_m_diamond_prices.qmd)

### Johnny M

Initial Description and Link: *TBD*

Revision/Addition Description and Link: *TBD*

### Jubilation B

Initial Description and Link: *TBD*

Revision/Addition Description and Link: *TBD*

### Kailot H

Initial Description and Link: `case_when()`, `summarize()`, `fct_reorder()`, and `ggplot2` on NY Knicks shot-chart data via `hoopR` — [kailot_h_knicks_shots.qmd](vignettes/kailot_h_knicks_shots.qmd)

Revision/Addition Description and Link: Extending NYC Dog License Analysis by combining `stringr`, `dplyr`, `tidyr`, `forcats`, and `ggplot2`-  [kevin_v_forcats_nyc_dogs.qmd](vignettes/kevin_v_forcats_nyc_dogs.qmd)

### Keenan R
Initial Description and Link: basic tidyverse functions used to analyze gender and pay [Keenan-gender-pay-analysis.qmd](vignettes/Keenan-gender-pay-analysis.qmd)

Initial Description and Link: *TBD*

Revision/Addition Description and Link: *TBD*

### Kenny J
Initial Description and Link: dplyr `across()` for working on many columns at once, using a food delivery orders dataset — [kenny_j_dplyr_across.qmd](vignettes/kenny_j_dplyr_across.qmd)

Revision/Addition Description and Link: Added `pivot_wider()` and a faceted ggplot2 box plot to Ummay R's iris `pivot_longer()` vignette — [PR #42](https://github.com/acatlin/FALL2026TIDYVERSE/pull/42)

Revision/Addition Description and Link: *TBD*

### Kevin V

Initial Description and Link: `fct_lump_n()`, `fct_collapse()`, and other forcats functions on the NYC Dog Licensing dataset — [kevin_v_forcats_nyc_dogs.qmd](vignettes/kevin_v_forcats_nyc_dogs.qmd)

   Revision/Addition Description and Link: Added points per shot, a Knicks vs. NBA comparison, and a player shot-mix breakdown (`pivot_wider()`, `pivot_longer()`) to Kailot H's Knicks shot-chart vignette — [PR #29](https://github.com/acatlin/FALL2026TIDYVERSE/pull/29)
   
Revision/Addition Description and Link: *TBD*

### Lakeranie B

Initial Description and Link: This project explores flight delays at JFK, LaGuardia, and Newark airports during 2013 using the nycflights13 dataset. I used Tidyverse packages such as dplyr and ggplot2 to clean, organize, and analyze flight records. The analysis compares departure delay rates by month and airline, using summary tables and visualizations to identify patterns.

[View My NYC Flight Delays Vignette](vignettes/Lakeranie_b_flight_delays.qmd)

Revision/Addition Description and Link: I extended Ellie Wilser's Electricity Mix Data vignette by analyzing how solar and wind electricity generation shares changed across five countries. Using Tidyverse functions such as filter(), mutate(), group_by(), summarise(), and pivot_wider(), I added a comparison of renewable electricity trends between 2000 and 2023, along with a line graph showing changes over time.

[View My Electricity Mix Extension](vignettes/ellie_w_tidyr_energy_mix.qmd)



### Lionel D

Initial Description and Link: *TBD*

Revision/Addition Description and Link: *TBD*

### Marlon N

Initial Description and Link: *TBD*

Revision/Addition Description and Link: *TBD*

### Marvyn G

Initial Description and Link: *TBD*

Revision/Addition Description and Link: *TBD*

### Mohd S

Initial Description and Link: *TBD*

Revision/Addition Description and Link: *TBD*

### Mubin E

Initial Description and Link: *TBD*

Revision/Addition Description and Link: *TBD*

### Muhammad I

Initial Description and Link: This vignette demonstrates how to use the **Tidyverse** to import, inspect, transform, summarize, and visualize an observational dataset. The dataset contains information about online news articles and the number of times each article was shared. (Muhammad_I_online_news_popularity_analysis_using_tidyverse.qmd)[vignettes/Muhammad_I_online_news_popularity_analysis_using_tidyverse.qmd]

Revision/Addition Description and Link: I extend the original work through data quality assessment, a reusable custom function, additional descriptive statistics, 95% confidence intervals, box plots, and formal Pearson correlation testing. These additions retain the original TidyVerse framework and research objectives. [PR # 35]  https://github.com/Muhammad-Imran91/FALL2026TIDYVERSE/commit/90ffdc609a84b4981994fb7385c623831e6b5a04

### Muntasir M
Initial Description and Link: Analyzing Vehicle Fuel Efficiency with Tidyverse. This vignette demonstrates how to use filter(), mutate(), group_by(), summarise(), arrange(), and ggplot2 to analyze and visualize vehicle fuel efficiency using the mpg dataset.

Initial Description and Link: *TBD*

Revision/Addition Description and Link: Extended [Ummay R's Iris vignette](vignettes/ummay_r_iris_pivot_longer.qmd) using data reshaping, feature engineering, descriptive statistics, visualizations, and correlation analysis.


### Nicholas W

Initial Description and Link: *TBD*

Revision/Addition Description and Link: *TBD*

### Paul T

Initial Description and Link: *TBD*

Revision/Addition Description and Link: *TBD*

### Renan C

Initial Description and Link: *TBD*

Revision/Addition Description and Link: *TBD*

### Samantha M

Initial Description and Link: *TBD*

Revision/Addition Description and Link: *TBD*

### Shanice S
Initial Description and Link: Using the 2019 NYC Subway Rider Survey dataset, my vignette utilizes the tidyverse packages to read a CSV, mutate date-times, and extract list values from over 10K records of historical data. [Vignette](vignettes/shanice_s_subwayrider.qmd)

Initial Description and Link: *TBD*

Revision/Addition Description and Link: *TBD*

### Steven M

Initial Description and Link: *TBD*

Revision/Addition Description and Link: *TBD*

### Supriya P
Initial Description and Link: `rename_with()` and `across()` from dplyr on FiveThirtyEight's Bad Drivers data, comparing driver behavior with car insurance premiums. [supriya_p_across_bad_drivers.qmd](vignettes/supriya_p_across_bad_drivers.qmd)

Revision/Addition Description and Link: Added a 1999 vs. 2008 comparison to Akash S's fuel economy vignette using `pivot_wider()` and a grouped `filter()`. [PR #53](https://github.com/acatlin/FALL2026TIDYVERSE/pull/53)

### Tenzin T
Initial Description and Link:This vignette demonstrates the implementation of Tidyverse packages to explore MTA Subway Hourly Ridership data for December 2024.[Tenzin_T_MTA_subway_ridership.qmd](vignettes/Tenzin_T_MTA_subway_ridership.qmd)

Initial Description and Link: *TBD*

Revision/Addition Description and Link: I extended Lakeranie's original Flight Delay vignette by adding two analyses:flight delay percentages by day of the week and the distribution of early, on-time, and delayed departures. I also added visualizations to present and compare the results.-[PR#33] (https://github.com/acatlin/FALL2026TIDYVERSE/pull/33)

### Ummay R
Initial Description and Link: `pivot_longer()` on the `iris` dataset — [ummay_r_iris_pivot_longer.qmd](vignettes/ummay_r_iris_pivot_longer.qmd)

Initial Description and Link: *TBD*

Revision/Addition Description and Link: Extended Kenny J's food-delivery vignette with multiple summaries using `across()`, data checks using `if_all()`, and a chart comparing mean and median delivery times. [PR #49](https://github.com/acatlin/FALL2026TIDYVERSE/pull/49)

### Valery S

Initial Description and Link: *TBD*

Revision/Addition Description and Link: *TBD*

### William A

Initial Description and Link: *TBD*

Revision/Addition Description and Link: *TBD*

### Yeimi P
Initial Description and Link: Demonstrates `dplyr`, `tidyr`, and `ggplot2` using New Jersey housing market data from 2016 to 2026. Analyzes quarterly home price index trends, year-over-year percentage changes, and visual comparisons using FHFA housing data — [yeimi_p_nj_housing_2016_2026.qmd](vignettes/yeimi_p_nj_housing_2016_2026.qmd)

Initial Description and Link: *TBD*

Revision/Addition Description and Link: Extended Akash Sourav's fuel economy vignette with historical MPG comparisons, annual gasoline expense estimates, driving scenario comparisons, and gasoline price sensitivity analysis using `pivot_wider()`, `pivot_longer()`, `across()`, `case_when()`, and `crossing()`. — [PR #48](https://github.com/acatlin/FALL2026TIDYVERSE/pull/48)

### Zaina H

Revision/Addition Description and Link: Extended Zaina H's Netflix vignette with an example of separate_longer_delim() to separate multiple directors into individual rows — [PR #28](https://github.com/acatlin/FALL2026TIDYVERSE/pull/28)
Initial Description and Link: Using a Netflix movies and TV shows dataset to demonstrate how TidyVerse functions can be used to clean and organize data, focused on separating genres into individual rows, counting the most common categories, and visualizing the results. [zaina_h_netflixgenres.qmd](vignettes/zaina_h_netflixgenres.qmd)

Revision/Addition Description and Link: *TBD*
