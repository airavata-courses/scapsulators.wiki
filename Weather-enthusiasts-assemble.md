Hello, and welcome to our humble abode fellow weather enthusiast.

## Motivation
Are you a **meteorologist, marine biologist, geologist** or any research scientist looking to understand how weather phenomena in a region, affect your research? Well look no further!

View and analyze any anomalies in weather parameters through our application's weather report GIF image.

Identifying weather anomalies at a specific point in time at a specific location, could lead to ground-breaking discoveries for reasoning oceanic-current disruptions, marine-life depletion, geological structure formations, etc. The possibilities are endless!


# Next Generation Weather Radar (NEXRAD) data: 
A network of 160 high-resolution S-band Doppler weather radars jointly operated by the National Weather Service, the Federal Aviation Administration, and the U.S. Air Force. The system itself captures information on precipitation and wind, and can be processed to map precipitation patterns and movement. <sup>[2](https://www.ncei.noaa.gov/products/radar/next-generation-weather-radar)</sup>

Currently, we support querying a specific radar-station's observations at a specific point in time to visualize:
<ol>
<li>Reflectivity: how dense the atmosphere was, and how strong the reflected RADAR signal was in Decibels relative to Z.</li>
<li>Spectrum width: how fast moisture particles are moving in atmosphere. Set of particles grouped together form one pixel on Volume-scan.</li>
<li>Radial Velocity of "scatterers":  how fast these "scatterers" are moving away from the Radar.</li>
</ol>

```
"scatterers" are what causes the transmitted signal to be returned to the Radar (eg: aerosols, hydrometeors and refractive index irregularities)
```


## Example requests:

<ul>
<li><b>Region</b> : SAN_FRANCISCO</li>
<li><b>Sub-region</b> : Santa</li>
<li><b>Timestamp</b> : Feb 1, 2021</li>
</ul>

![NEXRAD Visualization](https://user-images.githubusercontent.com/32123572/162117959-9b3cebc5-67e1-4ab5-a38d-6cfec2797f9e.gif)



# Modern-Era Retrospective analysis for Research and Applications (MERRA) data:
Used to drive analyses of the land surface (MERRA-Land) and atmospheric aerosols (MERRAero).

`ALBEDO` tells us the ability of surfaces to reflect heat from the sun. Light-coloured surfaces return a large part of the sunrays back to the atmosphere (high albedo). Dark surfaces absorb the rays from the sun (low albedo).

`LWGNTICE` tells us about the sea-ice net downward longwave flux. Sea-ice, snow on top of sea-ice and ice on land contributed equally to the region's albedo effect.

Both these features combined could help researchers (`climatologists, astrophysicists, astronomers`) understand heat absorption factors, side effects of climate change, etc.

## Example requests:

<ul>
<li><b>Feature</b> : ALBEDO</li>
<li><b>Timestamp</b> : March 31, 2020</li>
</ul>



![MERRA Visualization](https://user-images.githubusercontent.com/32123572/162117941-be6dd7c9-f1cc-4efa-90cd-80c7ab2c0130.gif)
