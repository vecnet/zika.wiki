# Map of Colombia

## Source of Map

We were provided with shapefiles of Colombia at the Admin3 level from the PIs. 

These original shapefiles are located in [`website/apps/home/static/shape_files`](https://github.com/vecnet/zika/tree/master/website/apps/home/static/shape_files)

From these shapefiles, we were able to convert to geoJSON (`website/apps/home/static/colombia-geojson/colombia_admin3.json`). 

## Creating the Map

We utilized the [LeafletJS](http://leafletjs.com) package to render the map from the geoJSON file. The map on the Zika portal is largely based on the [LeafletJS choropleth example](http://leafletjs.com/examples/choropleth/).

In order to utilize the geoJSON file we converted from the original shapefiles, we needed to convert it to a javascript file. To do this, we simply created a new javascript file (`website/apps/home/static/colombia-geojson/colombia_admin3.js`) in which we set the `var colombiaData` equal to the contents of the geoJSON.  

## Optimizing the Map

The `colombia_admin3.js` file is quite large (4.5 MB), making the loading of the map rather slow. We decided to look into ways to decrease this loading time for the map. 

There are several tools available to simplify geoJSON. 

[Mapshaper](http://www.mapshaper.org/) is on online tool that allows editing Shapefile, GeoJSON, TopoJSON and several other data formats. It is also available as a command line tool or a local web ui. See the mapshaper github page for more information: [https://github.com/mbloch/mapshaper](https://github.com/mbloch/mapshaper).

To simplify our geojson file, I first uploaded the `colombia_admin3.json` file to [mapshaper.org](https://github.com/mbloch/mapshaper). I selected simplify from the options at the right and was given the choice of which simplification algorithm to use. After reading about the different algorithms in both the help text and the [command line reference for mapshaper](https://github.com/mbloch/mapshaper/wiki/Command-Reference#-simplify), I decided on the Douglas-Peucker simplification algorithm. 

> "Douglas-Peucker (a.k.a. Ramer-Douglas-Peucker) produces simplified lines that remain within a specified distance of the original line. It is effective for thinning dense vertices but tends to form spikes at high simplification." [source](https://github.com/mbloch/mapshaper/wiki/Command-Reference#-simplify)

I then set the percentage (percentage of removable points to retain) to 50% and then 25% to create two new simplified geoJSON files. These are located at: `website/apps/home/static/colombia-geojson/col_adm3_25per_dp.json` and `website/apps/home/static/colombia-geojson/col_adm3_50per_dp.json`
These file names indicate the percentage that was used to generate them and that the Douglas-Peucker algorithm was selected. The new sizes of the files are as follows:

`website/apps/home/static/colombia-geojson/col_adm3_25per_dp.js`  is 1.7 MB

`website/apps/home/static/colombia-geojson/col_adm3_50per_dp.js`  is 2.3 MB

Currently, the Zika portal utilizes the geoJSON file generated with 25% of removable points retained.