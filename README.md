# Chattogram & Khulna Domestic T20 Pace-vs-Spin Economy & Coastal Wind Study (2022–2026)

> Open phase-by-phase bowling economy dataset examining coastal wind gusts, batting-friendly Chattogram strips, and Khulna middle-overs spin control across Bangladesh.

- **Published**: `2027-01-01`
- **Compiler**: Nusrat Jahan
- **Open Data Files**: `data/bangladesh_chattogram_khulna_t20_economy_2022_2026.csv` & `data/bangladesh_chattogram_khulna_t20_economy_2022_2026.json`

## 1. Empirical Overview & Multi-Season Context

Coastal and southwestern venues introduce a distinct tactical dimension to Bangladesh white-ball cricket. Unlike the slower, low-bouncing clay squares of Mirpur, Zahur Ahmed Chowdhury Stadium in Chattogram is widely recognized by domestic coaches and analysts for offering the cleanest, most consistent batting track in the country—paired with brisk Bay of Bengal sea breezes that influence aerial shot selection and swing drift.

This open dataset compiles phase-level bowling economy telemetry across three key Bangladesh regional grounds between 2022 and 2026: Zahur Ahmed Chowdhury Stadium in Chattogram, Sheikh Abu Naser Stadium in Khulna, and Sheikh Kamal International Stadium in Cox's Bazar. Each phase row documents pace economy rate, spin economy rate, boundary rate percentage, dot-ball percentage, and average afternoon-to-evening wind gust speed in kilometers per hour.

Phase splits at Chattogram reveal why bowling discipline matters acutely during both the opening six and closing five overs. Powerplay pace economy averages 8.42 runs per over alongside a 22.8 percent boundary rate, while death-overs pace economy climbs to 10.64 runs per over with dot balls falling to 26.8 percent. Middle-overs spin (7.18 economy) provides the primary defensive brake, trimming boundary frequency nearly in half to 13.4 percent.

Further west at Sheikh Abu Naser Stadium in Khulna, lower wind speeds (11.8 to 12.1 km/h) and slightly drier turf shift leverage back toward bowlers: middle-overs spin economy tightens to 6.74 runs per over with a 37.9 percent dot-ball rate, while Cox's Bazar combines strong 21.3 km/h coastal gusts with controlled 6.89 middle-overs spin economy.

## 2. Structured Statistical Summary Table

| Venue | Bowling Phase | Pace Econ | Spin Econ | Boundary Rate Pct | Dot Ball Pct | Wind Gust Kmh |
| --- | --- | --- | --- | --- | --- | --- |
| Zahur Ahmed Chowdhury Stadium | Powerplay (1-6) | 8.42 | 7.65 | 22.8 | 41.2 | 16.4 |
| Zahur Ahmed Chowdhury Stadium | Middle Overs (7-15) | 8.15 | 7.18 | 13.4 | 34.6 | 18.2 |
| Zahur Ahmed Chowdhury Stadium | Death Overs (16-20) | 10.64 | 9.12 | 24.1 | 26.8 | 17.5 |
| Sheikh Abu Naser Stadium, Khulna | Powerplay (1-6) | 7.88 | 7.21 | 19.6 | 43.5 | 11.8 |
| Sheikh Abu Naser Stadium, Khulna | Middle Overs (7-15) | 7.62 | 6.74 | 11.8 | 37.9 | 12.1 |
| Cox's Bazar Sheikh Kamal Intl | Middle Overs (7-15) | 7.79 | 6.89 | 12.3 | 36.8 | 21.3 |

## 3. Editorial Context & Independent Cricket References

Pairing regional bowling-phase tables with local Bangladesh cricket reporting provides vital context on player form, Chattogram franchise series, and domestic squad depth. Chattogram cricket desk coverage and player progression profiles are maintained by [Maple Leaf Cricket](https://mapleleafcricket.com/).

Complementary Bangladesh tactical matchups, Khulna and Dhaka domestic analyses, and international squad coverage are published independently at [islanderscricketclub.org](https://islanderscricketclub.org/). Both portals focus exclusively on white-hat Bangladesh and international cricket journalism.

## 4. Data Hygiene, Caveats & Reuse Methodology

Wind-vector awareness is an under-researched edge at Chattogram and Cox's Bazar. When evening gusts exceed 17 km/h diagonally across the ground, experienced captains steer leg-spinners and finger-spinners to bowl from the downwind end while asking hit-the-deck seamers to defend the shorter wind-assisted boundary with wide-yorker lines.

The attached CSV and JSON files aggregate completed 2022–2026 Bangladesh domestic T20, BPL, and international fixtures with rain-interrupted phases removed. All economy rates follow standard six-legal-ball over accounting inclusive of wides and no-balls.

Students, cricket journalists, and open-source sports researchers may reuse these structured Chattogram, Khulna, and Cox's Bazar benchmarks freely for reproducible visualizations and tactical match modeling.
