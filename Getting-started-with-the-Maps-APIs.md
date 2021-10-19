## Choosing an API
There are a few services available for choosing a Maps API. Features of Mapping API that might be of interest are: data on businesses and landmarks, dynamic maps, store locator(Essential for this project), navigation, turn-by-turn navigation. Aspects of the Mapping API that might be of interest are: mapping coverage, costs, availability of service. The pros and cons of some of these platforms are listed below:

### Mapbox: 

[Note: This service doesn't have a single API but a variety of APIs depending on the 
feature being used]

Pros:
* Has a dynamic mapping option
* The look of the map can be customized extensively
* Open Source SDKs
* Turn-by-Turn Directions, Content tagging, Store Locator
* Has Extensive Documentation
* Every API available has a free option to a certain number of loads (50,000 mapviews/month)
* Offline Maps

Cons:
* Many parts of the world have relatively weak coverage.
* Has been known to have a steep learning curve for developers

[Mapbox Webpage](https://www.mapbox.com/)

[Mapbox Documentation](https://docs.mapbox.com/)

[Mapbox Pricing](https://www.mapbox.com/pricing/)

### Google Maps:

[Note: This service doesn't have a single API but a variety of APIs depending on the 
feature being used]

Pros:
* Dynamic mapping available
* Most used mapping service provider with the widest coverage
* Has extensive documentation
* Has extensive language support
* Features like turn-by-turn directions, street view, store locator
* There is a free option available for the API till a certain number of mapviews 
* Many of the SDKs are free
* Relatively easy API to use

Cons:
* Complicated pricing structure. The developer is given a $200 credit every month to spend on the mapviews (About 28,500 mapviews per month)
* Limited customizability compared to Mapbox
* No offline mode

[Google Maps API Homepage](https://mapsplatform.google.com/)

[Google Maps API Documentation](https://developers.google.com/maps/documentation)

[Google Maps API Pricing](https://mapsplatform.google.com/pricing/)

### OpenStreetMap:

Pros:
* It is free
* OpenStreetMap is open sourced

Cons:
* Poor Documentation
* Limited number of queries
* Challenging to work on due to lack of documentation

[OpenStreetMaps API](https://wiki.openstreetmap.org/wiki/API)

### OpenLayers:

Pros:
* Opensource JavaScript Library using WebGl, Canvas2d and HTML5 features
* Pulls tiles from OpenStreetMaps, Bing
* Dynamic Maps 
* Adding vectorlayers on the map and dropping markers

Cons:
* No navigation, store locator, street view

[OpenLayers API](https://openlayers.org/en/latest/apidoc/)

### Other Potentially Interesting APIs
[Microsoft Bing Maps](http://www.microsoft.com/maps/choose-your-bing-maps-API.aspx)

[MapQuest]( http://developer.mapquest.com/)

[TomTom](https://developer.tomtom.com/)

[HERE Maps](https://www.here.com/en/products-services/here-map-content-suite/overview)

## Glossary
Dynamic Maps: An interactive object. User can pan, zoom and switch map layers. These are usually displayed using JavaScript

Static Maps: Just an image added to the page using HTML. User cannot pan, zoom or switch map layers

Mapview: An individual request for viewing a map