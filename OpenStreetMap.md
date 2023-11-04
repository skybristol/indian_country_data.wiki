OpenStreetMap (OSM) provides a public, open license dataset we can build on coupled with many different tools, techniques, and methodology for engaging individuals and groups in contributing.

# Data Access
There are many different ways of accessing and working with OSM data from the foundational APIs to abstractions in different programming languages and various types of data download. One method is to get a recent download for an area of interest and spin it up in a PostGIS instance where spatial operations and other work can be done. Here is one approach focused on the Cherokee Nation as an exemplar.

* Produce a boundary file in GeoJSON - I used the ArcGIS REST service to do this, projecting to EPSG:4326 for compatibility with the CRS used by OSM
* Download the latest snapshot of full OSM data in the binary PBF format for the state of Oklahoma from GeoFabrik - http://download.geofabrik.de/north-america/us.html
* Use the osmium tool to subset the OK data file to just those features in the CN reservation boundary

```osmium extract -p cn_res_boundary.geojson oklahoma-latest.osm.pbf -o cn.osm.pbf --overwrite```

* Load the subset to PostGIS using the osm2pgsql tool (after creating a new database)

```osm2pgsql -c cn.osm.pbf -d osm_cn```

From that point, we can use any number of tools to work with the data from PostGIS.

Note: I am also experimenting with methods that produce an RDF graph from OSM that may prove easier to work with and more comparable to Wikidata.

# Relationship with Wikidata
OSM has tags for Wikidata QIDs and Wikipedia pages. The Wikidata id tag provides a linkage between OSM nodes (points), ways (lines), and relations (polygons) with Wikidata entities. The schema for tags in OSM is more limited and more fixed than we have for Wikidata entities, and the query functionality for many types of analytical use cases will be better supported in the Wikidata model (including the use of GeoSPARQL on basic point location statements). A likely development pattern would be to identify existing relationships between entities in OSM and Wikidata,confirm and encode these in both systems to enable cross linkages, use OSM for the mapping functions it is best suited for, and use Wikidata for more rich attributes. We would limit OSM tags to those concepts that are better developed there, mapping to Wikidata properties where we can.