Model and Engine (15% of Project Documentation grade)
Put a copy of your Storymap here.  
List all components of your engine architectures and how they tie together. Draw a block diagram showing your data and control flows in the engine. 
For each block, describe how the functionalities will be implemented. If your app doesn't have its own engine, describe how you will use the platform- or 3rd-party SDKs to build your app. You can use your engine architecture slides from this assignment, but they must be accompanied by descriptive explanation. [Sample Model and Engine wiki](https://github.com/jvelez320/StatTrack/wiki/2.-Model-and-Engine)


## Routing Architecture
The application uses the [Google Maps SDK](https://developers.google.com/maps/documentation/ios-sdk) ([github](https://github.com/googlemaps/ios-maps-sdk)) for iOS to render the map and capture user interactions. Users select waypoints (animal sightings) by tapping on the map, which are collected and stored as geographic coordinates when other users upload sightings. The app will recommend sightings near the user’s currently selected sighting by combining the user’s preferences, sighting history, and data stored about other user sightings nearby. Upon selecting multiple sightings (waypoints), the app sends these coordinates to the [Google Directions API](https://developers.google.com/maps/documentation/directions/overview), which calculates the optimal route and returns an encoded polyline. The app then decodes this polyline, constructs a GMSPolyline object, and overlays it on the map to visually represent the route between the selected waypoints.


## AR Kit
- finalized sdk here
For each block, describe how the functionalities will be implemented.
@ishika add description here

## Image Classification API -- ???



## Sound Classification API -- ???

## Wiki/Web Server -- ???
- how are we scraping the specific data we need @backend

# other apis and sdks and parts of the engine