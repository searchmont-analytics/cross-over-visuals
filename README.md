# Crossover Days Near Searchmont

An interactive story page about **fire-weather crossover** around Searchmont, Ontario: the days when the noon temperature in °C meets or passes the relative humidity in %. Fire crews use that as a rule of thumb for potentially severe fire behaviour.

The page covers 65 fire seasons (1962–2026) at six federal weather stations near Searchmont, using noon observations from the Canadian Wildland Fire Information System (CWFIS).

## What's in the story

1. **What crossover looks like.** Every crossover day, plotted against the line where temperature equals humidity.
2. **Low by the water, routine inland.** Crossover days per 10 fire seasons at each station.
3. **The spring window.** Crossover days by week of the fire season.
4. **2023.** The late-May dry spell when even the Lake Superior shoreline stations crossed.
5. **More close calls in the 2020s.** Near-crossover days per season at Sault Ste. Marie A.
6. **What it means for Searchmont.** Fine-fuel dryness on crossover days, and FireSmart timing.

## Chart colours and theme

A round palette button in the lower-right corner opens the display options (click away from it, or press Esc, to close them):

- **Colours:** **Bright** (default), **Vivid**, or **Colour-blind safe** (based on the Okabe–Ito palette). Each has its own light- and dark-mode shades.
- **Theme:** **Auto** (follows the reader's device setting, the default), **Light**, or **Dark**.

The page remembers each reader's choices. To share a link that opens with particular settings, add them to the address, for example `?colors=cb&theme=dark` (`colors` can be `bright`, `vivid` or `cb`; `theme` can be `auto`, `light` or `dark`). All three palettes were checked for separation under common types of colour blindness. Each chart also has a legend and hover labels, so colour never carries meaning on its own.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole page: HTML, CSS and the d3 chart code. d3 v7 loads from jsDelivr. |
| `data/crossover_days.json` / `.csv` | Every crossover day: station, temperature, RH, dew point, wind, FFMC, ISI, BUI, FWI and days since rain. |
| `data/station_years.json` / `.csv` | For each station and season: days with noon readings (April 1 to October 31), crossover days, near-crossover days (RH within 10 of temperature) and US-style crossover days (°F ≥ RH%). |
| `data/spell_2023.json` | Daily noon temperature and RH, May 15 to June 15, 2023, at Sault Ste. Marie A, Lake Superior PP and Wawa A. |
| `data/stations.json` | Station locations, elevations and distances from Searchmont. |

## Data and method

- **Source:** CWFIS station files from Natural Resources Canada (`cwfis.cfs.nrcan.gc.ca/downloads/fwi_obs/`), decades 1960s to 2020s, plus the CWFIS GeoServer layer `public:firewx_stns` for the 2026 season. These files include federal stations only; Ontario's provincial fire-weather stations aren't among them.
- **Stations:** Sault Ste. Marie A (44 km SW), Montreal River (68 km N), Lake Superior PP (121 km NNW), Elliot Lake A (124 km ESE), Chapleau A (131 km NE) and Wawa A (145 km N). Where a site was renumbered, its IDs are joined into one record, with each day counted once.
- **Noon readings** understate crossover, since the afternoon peak is usually hotter and drier.
- **Gaps:** Sault Ste. Marie A is missing most of 2012 and early 2013. Chapleau A has no data in 1976 or 2021–2023. Wawa A is missing 2011 and 2018. Montreal River covers 2004–2007, Elliot Lake A 1994–1999 and Lake Superior PP 2014 onward.

Data citation: Canadian Wildland Fire Information System, Natural Resources Canada, Canadian Forest Service.

## Viewing locally

The page loads its data with `fetch`, so open it through a local web server rather than as a file:

```
python -m http.server 8000
```

Then browse to `http://localhost:8000`.
