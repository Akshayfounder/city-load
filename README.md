# City Load

A study tool for urban sustainability: what one roof can carry. Enter a roof area, the local
rainfall and sun, and the tool returns the water it can harvest, the power it can make, the
carbon that avoids, and how many litres a day that is per person.

Built for UrbanForge: Engineering Tomorrow's Cities, track: Sustainable Cities.

## Why

Urban sustainability is taught as policy language. It is easier to understand as four
multiplications on one roof: rain times area times runoff, sun times area times efficiency,
and the gap between what the roof gives and what the people under it need. Change one number
and watch which card moves.

## What it does

- Roof area, people, rainfall, runoff coefficient, sun, panel efficiency, performance ratio,
  grid carbon factor.
- Rain harvested in m3/yr, solar generated in kWh/yr, carbon avoided in kg CO2e/yr, and water
  per person per day.
- A demand bar: how much of the building's water the roof covers, and how much still comes
  from elsewhere.
- A drill panel that asks questions built from the numbers on screen.

## The arithmetic

- Harvest (litres) = roof area (m2) x rainfall (mm) x runoff coefficient
- Solar (kWh) = roof area x sun (kWh/m2/yr) x panel efficiency x performance ratio
- Carbon avoided (kg) = solar kWh x grid factor (kg CO2e/kWh)
- Demand (litres) = people x 135 litres/day x 365

## Honest limits

Indicative annual figures only. No storage, no seasonality, no shading, no soiling, no
downtime, no pipe losses. A real scheme needs a survey, a monsoon-by-monsoon water balance
and an electrical design. The 135 litres per person per day figure is a planning norm, not a
measurement of any particular building.

## Run it

Open `index.html`. One file, no dependencies, nothing leaves the page.

MIT licensed.
