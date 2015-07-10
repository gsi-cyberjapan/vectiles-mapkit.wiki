Download a copy of this repo
============================
There are several way to do so, but the simplest way is to download a [https://github.com/gsi-cyberjapan/vectiles-mapkit/archive/master.zip](ZIP) and extract files from it.

Download your shapefile data
============================
Download your shapefile data. In this example Global Map Singapore is used.

Convert your shapefile data into GeoJSON vector tiles
=====================================================
If you put your shapefile data at ~/Downloads/sgp/*.shp, following is the process to create GeoJSON vector tiles of zoom level 8 into a directory (folder) named 'out'.
```
$ ruby convert.rb out 8 ~/Downloads/sgp/*.shp
```

Run the server and see the result
=================================
```
$ ruby server.rb
$ open http://localhost:8080/
```