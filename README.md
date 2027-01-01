# flood-data-repo

Coastal flooding for the United States coast, region by region, as map tiles: how far above mean higher high water the water must rise to reach each patch of ground, from the sea or as low-lying ground, and the ground's own height.

Built once a region; NOAA's source files change rarely, and are looked at every 30 days.

Beside the tiles, a table of NOAA's tidal water-level stations: each station's tidal datums, the National Weather Service's coastal flood levels, its highest water observed and NOAA's 2022 sea level rise scenarios at the station, and two averages of its high tides made here, never a datum of NOAA's: the last 30 days', from preliminary water levels and read every week, and the last three years', from verified ones. The rest is read every four weeks.

## Sources and credits

Elevation and tidal surfaces: NOAA Office for Coastal Management, Sea Level Rise Viewer data (coast.noaa.gov/slrdata). A U.S. Government work; NOAA provides it as a planning reference, not for navigation, permitting or other legal purposes.

Tide stations: NOAA Center for Operational Oceanographic Products and Services (CO-OPS), tidesandcurrents.noaa.gov, its datums, flood levels and sea level rise projections. A U.S. Government work.

Flood levels: NOAA National Weather Service, National Water Prediction Service (water.noaa.gov), in feet above each gauge's zero, turned here to meters on the station's datum; CO-OPS' where that service has none. In the public domain; this table is not an official National Weather Service product.
