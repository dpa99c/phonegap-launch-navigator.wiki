# App location type support 

The following table illustrates which types of location input are supported by which apps.

- An "address" e.g. "Buckingham Palace, London, UK"
- A "lat/lon" co-ordinate pair e.g. "52.345,-4.567"

| Platform | App | Address| Lat/Lon |
|-|-|:-:|:-:|
| Android | Google Maps (Map mode) | X | X |
| Android | Google Maps (Turn-by-turn mode)| X | X |
| Android | Waze | X | X |
| Android | CityMapper | X | X |
| Android | Uber | X | X |
| Android | Yandex | | X |
| Android | Sygic | | X |
| Android | HERE Maps | | X |
| Android | Moovit | | X |
| Android | Lyft | | X |
| iOS | Apple Maps | <sup>[\[1\]](#apple_maps)</sup> | X |
| iOS | Google Maps | X | X |
| iOS | Waze | | X |
| iOS | Citymapper | X | X |
| iOS | Navigon | | X |
| iOS | Transit App | | X |
| iOS | Yandex | | X |
| iOS | Uber | | X |
| iOS | Tomtom | | X |
| iOS | Sygic | | X |
| iOS | HERE Maps | | X |
| iOS | Moovit | | X |
| iOS | Lyft | | X |
| Windows | Bing Maps | X | X |

<a name="apple_maps">[1]</a>: Although Apple Maps supports launching with location inputs as an address, this must be formatted as an [address dictionary](https://developer.apple.com/documentation/contacts/cnpostaladdress) in which the address is split into known fields such as street, city and state. The simplest way to achieve this, given an input address formatted as a single string, is to use the geocoder hence direct/offline input of an address to launch Apple Maps without using geocoding is not supported by this plugin.

# Geocoding

If `navigate()` is passed a location type which the selected app doesn't support:

- by default it will attempt to geocode an address to lat/long coords or reverse-geocode lat/lon coords to an address. 
- error callback will be invoked if:
  - geocoding is disabled by passing `enableGeocoding: false` in the options object
  - there is no internet connection to perform the remote geocode operation
  - geocoding fails (e.g. an address cannot be found for the given lat/long coords)