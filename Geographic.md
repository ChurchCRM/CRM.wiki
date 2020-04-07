
ChurchCRM provides various geographic capabilities including:
*  Converting street addresses to Latitude/Longitude coordinates (Geocoding)
*  Rendering in-browser maps to display locations of People / Families
*  Identifing families in close proximity to eachother

## Address Lookup - Geocoding

ChurchCRM stores the latitude and longitude with each family in order to render push-pins on maps and to caluclate proximity between families.

Converting a given street address into coordinates requires ChurchCRM to be configured with a Geo coding services.  We curretly support the Google Maps Geocoding API, and Bing Maps Geocoding API.

### Google Maps Geocoding API
In order to use the Google Maps Geocoding API, you _must_ configure an API key in the Google Cloud Admin panel.  At the time of this writing (March 2020), creating and using Maps API keys for Geocoding is free below a threshold.  

Documentation for creating the API keys is available here: https://cloud.google.com/docs/authentication?hl=en

While creating a Google Maps Geocoding API key, please ensure to configure the API restrictions appropriately:
*  Application Restrictions
   *  IP Addresses - supply the IP Address of your ChurchCRM server
*  API Restrictions
   * Geocoding API

*_Improper API key restriction configuration could result in unexpected charges to your Google Cloud account_*

Be aware, if setting up referrer restrictions Google handles subdomains discretely. For example, if you want to allow requests from `<anything>.yourdomain.example` **and** `yourdomain.example` you would need to define two *separate* restrictions like this:
1. `*.yourdomain.example/*`
2. `yourdomain.example/*`

This will allow any subdomain and the root domain (`yourdomain.example`) to use your API keys. So all the following examples could potentially use your API key(s):
* `yourdomain.example`
* `crm.yourdomain.example`
* `www.yourdomain.example`

However, this would fail:
* `crm.here.yourdomain.example` <-- THIS WOULD FAIL; note second subdomain!

You would need to add another permission for the API key such as `*.*.yourdomain.example/*`. It's a little tedious, but this is how Google "do".

### Bing Maps Geocoding API
* To be determined* 

## In-App Maps
From the People Dashboard, a "Family Map" button is available.

This allows you to visualize the locations of all families by classification.

In order for this map to appear, you must have a correctly configured Google Maps API key: 
*  Application Restrictions
   *  HTTP Referrers - supply the fully qualified domain name portion of the URL from which your ChurchCRM users will access the application. 

*  API Restrictions
   * Maps Javascript API

*_Improper API key restriction configuration could result in unexpected charges to your Google Cloud account_*

Additionally, only families which have been successfully resolved using the configured geocoder in your ChurchCRM installation.


## How do I find Families that live close to each other?

Select _"Family Geographic Utilities"_ from the _"People"_ menu, then select a Family from the list. Press _"Show Neighbors"_ and this page will update with the nearest neighbor families listed at the bottom. The Maximum number of neighbors and Maximum distance fields are used to limit the number of neighbor families displayed.

## Are other types of maps available?

The _"Family Geographic Utilities"_ page can also make annotation files for the GPS Visualizer web site or the Delorme Street Atlas USA map program. To make an annotation file select the desired format and press _"Make Data File"_.
