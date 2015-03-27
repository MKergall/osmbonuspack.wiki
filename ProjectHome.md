osmdroid is a library to interact with OpenStreetMap data inside an Android application. It offers an almost full/free replacement to Android map objects: MapView, MapController, Overlays, etc.

This "OSMBonusPack" library complements osmdroid with (very) useful classes:
  * [Markers](Tutorial_0.md) with nice and flexible "cartoon-bubbles",
  * [Routes and Directions](Tutorial_1.md),
  * [Points of Interests](Tutorial_2.md) (directory services),
  * [Marker Clustering](Tutorial_3.md),
  * Polyline, [Polygon](Tutorial_5.md) and [GroundOverlay](Tutorial_5.md), similar to their Google Maps equivalents,
  * Support for [KML and GeoJSON](Tutorial_4.md) content,
  * Geocoding and Reverse Geocoding,
  * Integrated Cache Management tools for off-line maps
  * and more...

Have a look to the [Features](Features.md).

The [OSMNavigator](OSMNavigator.md) application demonstrates the use of these classes. This is a generic-purpose Map/Navigation tool, including a KML viewer and editor.

# Examples #

Geocoding, route display, bubble on the destination with the address and an image<br />\
[[images/osmnavigator_1_1.png]]

Turn-by-turn instructions shown in bubbles (with instructions in the default language of the phone):<br />
[[images/osmbonuspackdemo_2_1.png]]

The same turn-by-turn instructions shown in list view:<br />
[[images/osmbonuspackdemo_3_1.png]]

Searching for fuel stations along the route:<br />
[[images/osmbonuspackdemo_4_1.png]]

Searching fo cinemas inside an area, with clustered markers:<br />
[[images/osmbonuspackdemo_4_2.png]]

Showing Wikipedia POIs related to the current map view. In the bubble, the "more info" button will open the full Wikipedia page: <br />
[[images/osmbonuspackdemo_5_3.png]]

Showing geolocalized Flickr photos related to the current map view:<br />
[[images/osmbonuspackdemo_6_1.png]]

Showing geolocalized Picasa photos related to the current map view: 1) on the map, and 2) as a list view<br />
[[images/osmnavigator_7_1.png]]
[[images/osmnavigator_8_1.png]]

When searching a place by name, shows its enclosing polygon<br />
[[images/osmbonuspackdemo_9_2.png]]

MapBox Satellite maps in OSMNavigator:<br />
[[images/osmbonuspackdemo_10_1.png]]

Support for KML content. Example: on the left, a Google Maps "My Places", rendered with OSMBonusPack on the right:<br />
[[images/osmbonuspackdemo_12.png]]
[[images/osmbonuspackdemo_11.png]]

<h1>How to use it</h1>
Start with the <a href='HowToInclude.md'>installation guide</a>, then follow the <a href='Tutorial_0.md'>Tutorials</a>.<br>
<br>
In the <a href='http://code.google.com/p/osmbonuspack/source/browse/#svn%2FBonusPackDownloads'>Downloads</a>, you will find the library (jar file), the javadoc, and the <a href='OSMNavigator.md'>OSMNavigator</a> application.