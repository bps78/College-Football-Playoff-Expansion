
# College Football Playoff Expansion

![R](https://img.shields.io/badge/Language-R-276DC3?logo=r&logoColor=white)
![Monte Carlo](https://img.shields.io/badge/Method-Monte%20Carlo%20Simulation-blue)
![Sport](https://img.shields.io/badge/Sport-College%20Football-green)

## Project Overview

How often would an expanded College Football Playoff produce a national champion that would have been excluded from the original four-team format?

This project investigates the impact of playoff expansion on national championship opportunities by reconstructing and simulating historical college football seasons under alternative playoff formats. Using statistical modeling and Monte Carlo simulation, we quantify how playoff size and seeding rules influence championship probabilities.

## Key Findings

| Playoff Format | Uncalibrated Probability | Calibrated Probability |
|---|---:|---:|
| 12 Teams — Conference Champion Byes | 20.0% | 44.4% |
| 24 Teams | 23.0% | 60.6% |

*Probability that the national champion comes from outside the historical four-team playoff field, averaged across the 2014–2023 seasons.*

- Playoff expansion creates meaningful championship opportunities for teams previously excluded from the postseason.
- Awarding first-round byes by committee ranking rather than conference championship status reduced the calibrated 12-team estimate from 44.4% to 40.6%.
- Expanded formats increased semifinal and championship opportunities for Group of Five programs.
- The magnitude of these effects depends substantially on the calibration of matchup probabilities.

## Data

Data was collected from [College Football Data](https://collegefootballdata.com/) using the `cfbfastR` package.

| Dataset Characteristic | Value |
|---|---:|
| Seasons Collected | 2014–2024 |
| Cleaned FBS Games | 8,277 |
| Model Fitting Games | 7,843 |
| Postseason Evaluation Games | 434 |
| Unique Teams Across Seasons | 135 |
| Simulations per Season and Format | 10,000 |

The primary analysis focuses on the 2014–2023 seasons, with the 2024 season examined separately as a comparison against the first actual 12-team playoff.

## Methodology

### 1. Data Collection and Preparation

- Collect historical game results, CFP committee rankings, conference champions, and quarterback statistics.
- Filter games to include completed FBS-versus-FBS matchups.
- Construct home-field advantage, winning streak, and quarterback status variables.

### 2. Bradley–Terry Modeling

Fit season-specific Bradley–Terry models to estimate team strengths and head-to-head win probabilities.

Three model specifications are evaluated:

- Baseline team strength and home-field advantage
- Baseline model with winning streak information
- Extended model incorporating quarterback status

Bias-reduced estimation is used to obtain finite strength estimates for teams with undefeated or winless records.

### 3. Probability Calibration

Evaluate predicted matchup probabilities against historical postseason outcomes and apply cross-season calibration to reduce overly confident predictions.

Compare raw and calibrated probabilities to assess the sensitivity of simulation results.

### 4. Monte Carlo Simulation

Reconstruct historical playoff brackets under four configurations:

- Original four-team playoff
- 12-team playoff with conference champion byes
- 12-team playoff with committee ranking byes
- Hypothetical 24-team playoff

Simulate each bracket 10,000 times per season using the estimated matchup probabilities.

### 5. Comparative Analysis

Evaluate the effects of expansion on:

- Individual team championship probabilities
- Championship opportunities outside the original four-team field
- Historical champions' chances of repeating
- Lower-seeded teams and Group of Five programs
- Alternative playoff seeding structures

## Tools & Technologies

| Tool | Application |
|---|---|
| R | Statistical computing and analysis |
| cfbfastR | College football data acquisition |
| BradleyTerry2 | Team strength and matchup modeling |
| dplyr / tidyr | Data manipulation and preparation |
| ggplot2 | Data visualization |
| Monte Carlo Simulation | Probabilistic playoff reconstruction |

## Limitations

- Team strengths are assumed to remain constant within each season.
- Historical committee rankings are held fixed across alternative formats.
- Injuries, roster changes, and changing regular-season incentives are not fully represented.
- Championship probability estimates are sensitive to model calibration.

The results describe potential outcomes under the modeled assumptions rather than establishing which playoff format is objectively best.

## Conclusion

Expanding the College Football Playoff meaningfully broadens championship opportunities beyond the traditional four-team field. Both playoff size and seeding structure influence the distribution of those opportunities, highlighting the importance of statistical modeling when evaluating postseason formats.

---

*Completed as part of STAT 441 at the University of Wisconsin–Madison.*
