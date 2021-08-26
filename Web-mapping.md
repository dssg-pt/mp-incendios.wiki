Most frameworks will require data to be hosted as some type of map service, feature service, or tile service. Map services return images of the map layer in response to a request that includes the boundary box of the client side map. Feature services return geometry as json which the client renders as graphics over a base map.

If data is small enough, you can avoid running a spatial server by converting it to geo json and including it as static content in your application. Many of the client frameworks have libraries for reading geojson and rendering it as graphics. Leaflet is a nice lightweight js mapping API that makes it easy to render geojson as map graphics layers.

https://leafletjs.com/examples/geojson/

Web service that receives a zipped shapefile (POST request) and returns json that can be used to generate graphics. I'm not sure if it's licensed for free use in production but it might be helpful in experimenting with client side code and graphics rendering.

https://www.arcgis.com/sharing/rest/content/features/generate?filetype=shapefile&publishParameters={"name":"testline","targetSR":{"latestWkid":3857,"wkid":102100},"maxRecordCount":1000,"enforceInputFileSizeLimit":true,"enforceOutputJsonSizeLimit":true}&f=json

Use OpenLayers and if you can't install GeoServer to host your map layers you can store the data in GeoJSON or local KML files if you'd like.

# ArcGIS Online 

A map you create in ArcGIS Online is an interactive map that displays geographic information to tell stories and answer questions. These maps are available to a wide audience and include multiscale basemaps, operational layers targeted to a specific audience, and information pop-ups that allow users to drill into specific features they are interested in. They also support visualization, editing, analysis, and time. They are the basis of web apps and can be viewed on a wide variety of clients, including mobile devices, desktop applications, and web browsers.

https://doc.arcgis.com/en/arcgis-online/create-maps/create-maps-and-apps.htm

Can I use ArcGIS Online free?
Yes, if it is for noncommercial use. With a free public account, you can create, store, and manage maps, scenes, and apps, and share them with others. You also get access to content shared by Esri and GIS users around the world.

https://doc.arcgis.com/en/arcgis-online/reference/faq.htm#anchor4

Using time animation in web apps helps app authors showcase changes in their data over time. The Media Map configurable app includes an option to enable the time slider, which can be configured to show data cumulatively over time or in intervals within a set period of time.

https://www.esri.com/arcgis-blog/products/arcgis-online/mapping/display-time-enabled-data-in-media-map/

# QGIS2Web

The exported map resides on your computer. While you can see it in action, it is not very useful since you cannot share it with anyone. For others to be able to see the map, you need to upload it to a web server. While the upload process will vary on the type of server you have access to - a cheap and easy way to publish your map on the web would be to use any of the public cloud storage services.

https://www.qgistutorials.com/en/docs/3/web_mapping_with_qgis2web.html

Qgis2web will take most of your data in the project and convert it to geojson files and will use Openlayers or Leaflet to make the web map files.

https://github.com/tomchadwin/qgis2web

https://www.gislounge.com/a-web-mapping-tutorial-for-beginners/
