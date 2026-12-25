# Global CO₂ Emissions Analysis

Who emits the most CO₂, how that has changed since 1750, and whether economies are becoming less carbon-intensive. Built with Python and Power BI.

## Key findings

- The world emitted **37,792 Mt** of CO₂ in 2023: 36,675 Mt from countries and 1,117 Mt from international aviation and shipping.
- **China (31.5%), the United States (13.0%), India (8.1%), Russia (4.8%) and Japan (2.6%)** produced 60.0% of the world total in 2023.
- Averaged over 1950–2023, the United States emitted the most per year (4,627 Mt), followed by China (3,653 Mt). India averaged 823 Mt.
- Emissions per person in 2023 were 14.3 t in the United States, 8.4 t in China and 2.1 t in India. The world average was 4.7 t.
- Between 1990 and 2022, CO₂ per dollar of world GDP fell by 46%, but total emissions still rose by 64%.

![Global CO₂ emissions](charts/global_trend.png)
![Top 10 emitters](charts/top10_emitters.png)
![Emissions by continent](charts/continents.png)

## Files

| File | Contents |
|---|---|
| `Global_CO2_Emissions_Analysis.ipynb` | The full analysis |
| `data/co2_emission.csv.gz` | The source dataset |
| `charts/` | Charts saved by the notebook |
| `Dashboards.pbix` | Power BI dashboard |
| `clean2.xlsx` | Reduced dataset used by the dashboard |

> **Note:** the Power BI dashboard is being corrected. It currently adds aggregates such as World and Asia to the country figures, so its totals are too high. Use the notebook's figures until it is updated.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook Global_CO2_Emissions_Analysis.ipynb
```

Then choose **Run > Run All Cells**.

## Method notes

- **Countries and aggregates:** the dataset lists aggregates (World, continents, income groups) next to countries. Rows with an `iso_code`, plus Kosovo, are treated as countries. Global totals use the World row.
- **Check:** the notebook confirms that countries + international aviation + international shipping equal World, within 1 Mt.
- **Averages** cover 1950–2023 for every country, because records start in different years.
- **Missing values** are left as missing in the notebook. `clean2.xlsx` contains zeros where the source has no data, so a 0 there can mean "no data".
- **GDP** data ends in 2022, so the GDP and correlation charts stop there.
- **Emissions** cover fossil fuels and industry. Land-use change is not included.

## Data source

[Our World in Data, CO₂ and Greenhouse Gas Emissions](https://github.com/owid/co2-data), November 2024 release (commit `c67340b`), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
