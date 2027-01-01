# Electricity Subsidies, Cost Recovery and Household Incidence in Pakistan

Senior Project (SPROJ), BS Economics & Mathematics, Lahore University of Management Sciences (LUMS), Spring 2026.
Supervisor: Prof. Syed Muhammad Hasan. Team: Muhammad Ahmad Mir, Ahsan Rizwan, Syed Tabish Khaqan Balkhi, Azeem Sayani.

## The question

Pakistan's Tariff Differential Subsidy (TDS) is meant to keep electricity affordable for poor households, but it is also a major driver of the power sector's circular debt. We asked two questions:

1. **Macro:** Do subsidies, tariffs, electricity consumption and unemployment affect how much of their billing Pakistan's distribution companies (DISCOs) actually recover?
2. **Micro:** Do subsidies really reach lower-income households?

## Data

- **Utility-level panel, 2015–2024 (N = 60):** recovery rates, average tariffs, consumption (GWh) and subsidy volumes for Pakistani DISCOs, including the utilities serving Karachi (K-Electric), Lahore (LESCO), Islamabad (IESCO), Multan (MEPCO) and Peshawar (PESCO). Sources: NEPRA tariff determinations, utility annual reports and government and regulatory reports. All values were deflated to adjust for inflation.
- **Household survey data (FY2013-14, FY2015-16, FY2018-19):** household electricity costs and incomes from the LUMS Data Center survey, combined with official slab-wise tariff schedules from the Pakistan Economic Survey and K-Electric/NEPRA tariff archives.

## Method

**1. Fixed-effects panel regression (macro).**
Recovery rate (0 to 1) regressed on average tariff, electricity consumption, subsidy volume and regional unemployment, with DISCO fixed effects to control for time-invariant differences such as governance and local conditions.

**2. Household subsidy reconstruction (micro).**
- Estimated each household's monthly consumption (units) from its electricity bill and the applicable tariff.
- Assigned households to official tariff slabs (Lifeline, Protected 1 and 2, Regular, High Consumption).
- Rebuilt the per-unit subsidy for every slab, city and year as *utility tariff − GoP applicable rate*.
- Household subsidy = estimated consumption × slab subsidy. Compared across income quintiles and cities.

## Key results

Fixed-effects (within) estimates. Dependent variable: recovery rate.

| Variable | Coefficient | p-value | Reading |
|---|---|---|---|
| Average tariff (Rs/kWh) | −0.00237 | 0.037 | +1 Rs/kWh → recovery falls ~0.24 pp |
| Unemployment rate (%) | −0.01303 | 0.031 | +1 pp unemployment → recovery falls ~1.30 pp |
| Electricity consumption (GWh) | 3.41 × 10⁻⁶ | 0.078 | +1,000 GWh → recovery rises ~0.34 pp |
| Subsidy (Rs billion) | 0.0000627 | 0.554 | No significant effect |

Within R² = 0.72; overall F(4, 50) = 31.46, p < 0.001.

- **Subsidies don't buy better recovery.** The volume of TDS had no significant effect on how much DISCOs collect.
- **Affordability drives defaults.** Higher tariffs and higher unemployment both significantly reduce recovery, so aggressive cost-reflective tariff hikes can backfire on collections.
- **Subsidies are poorly targeted.** In absolute terms, upper-income quintiles received more subsidy than lower ones in most cities. Karachi and Islamabad showed high subsidy exposure despite relatively high household incomes.

## Policy takeaways

- Target subsidies (for example through BISP/NSER) rather than simply cutting them.
- Reform the "meter-to-cash" chain (metering, billing, theft reduction). Operational efficiency, not subsidy size, drives recovery.
- Restructure tariff slabs: extend lifeline protection and reduce subsidy intensity in middle and upper slabs.

## Repository contents

```
report/   Full written report (PDF)
slides/   Final presentation (PDF)
results/  Regression output table
```

## Skills demonstrated

Panel econometrics (fixed effects), data collection and cleaning from regulatory sources, household-level microsimulation, policy analysis and presentation of findings.
