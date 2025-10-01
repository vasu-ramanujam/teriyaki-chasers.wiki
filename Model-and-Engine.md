Model and Engine (15% of Project Documentation grade)
Put a copy of your Storymap here.  
List all components of your engine architectures and how they tie together. Draw a block diagram showing your data and control flows in the engine. 
For each block, describe how the functionalities will be implemented. If your app doesn't have its own engine, describe how you will use the platform- or 3rd-party SDKs to build your app. You can use your engine architecture slides from this assignment, but they must be accompanied by descriptive explanation. [Sample Model and Engine wiki](https://github.com/jvelez320/StatTrack/wiki/2.-Model-and-Engine)

<img width="2500" height="1666" alt="Story Map - FINAL" src="https://github.com/user-attachments/assets/56ec75a7-5516-44c4-8ef3-cf806821b79c" />


To finish trello board:
[each card requires (a) title that matches story map (b) acceptance criteria (c) implementation details (d) skeletal product label]

tbd: assign sprints and members to cards
- @vasu view sighting pin information card
- GPS Coordinates (stage 2) - Xiaolan
- Animal info retrieval (stage 3) - Edgar
- Post sighting pin (stage 4) - Alvin
- view User dashboard - Xingge


To finalize engine architecture:
- add specific image/sound classification apis @edgar
- add the specific wiki/scraping api @owen
- add database?
- colors / formatting @vasu
- descriptive paragraph of how the blocks tie together @xiaolan

## Database 
- not necessary for now? will ask teacher tmrw

## Routing Architecture
The application uses the [Google Maps SDK](https://developers.google.com/maps/documentation/ios-sdk) ([github](https://github.com/googlemaps/ios-maps-sdk)) for iOS to render the map and capture user interactions. Users select waypoints (animal sightings) by tapping on the map, which are collected and stored as geographic coordinates when other users upload sightings. The app will recommend sightings near the user’s currently selected sighting by combining the user’s preferences, sighting history, and data stored about other user sightings nearby. Upon selecting multiple sightings (waypoints), the app sends these coordinates to the [Google Directions API](https://developers.google.com/maps/documentation/directions/overview), which calculates the optimal route and returns an encoded polyline. The app then decodes this polyline, constructs a GMSPolyline object, and overlays it on the map to visually represent the route between the selected waypoints.


## AR Kit
- finalized sdk here
For each block, describe how the functionalities will be implemented.
@ishika, @alvin  add description here

## Image Classification API -- ???
@edgar


## Sound Classification API -- ???
@xingge

## Animal Information Retrieval
Once the application has successfully classified the animal in question (via image/sound), the species name of the animal can be used to make a request to the [Wikipedia REST API](https://en.wikipedia.org/api/rest_v1/). The API can return a summary of that species' page or the entire HTML of the page which can be parsed for the desired information if the summary does not contain it. The summary API endpoint will contain a link to an image for that page, which can also be retrieved and displayed to the user.



# other apis and sdks and parts of the engine