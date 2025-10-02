Model and Engine (15% of Project Documentation grade)
Put a copy of your Storymap here.  
List all components of your engine architectures and how they tie together. Draw a block diagram showing your data and control flows in the engine. 
For each block, describe how the functionalities will be implemented. If your app doesn't have its own engine, describe how you will use the platform- or 3rd-party SDKs to build your app. You can use your engine architecture slides from this assignment, but they must be accompanied by descriptive explanation. [Sample Model and Engine wiki](https://github.com/jvelez320/StatTrack/wiki/2.-Model-and-Engine)

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/d5a30f6a-95d5-46d1-bb12-6bfe4e5121d6" />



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

## Image Classification API (Potential Combination with sound)
<img width="886" height="300" alt="Screenshot 2025-10-01 at 22 39 36" src="https://github.com/user-attachments/assets/bd135ad9-4631-4d78-953c-7676dd8af6ab" />
Our image/audio identification system uses a fine-tuned fallback approach to ensure reliable species identification. The workflow begins by sending user-uploaded images or audio files to OpenAI's GPT-4 Vision API (for photos) or Whisper + GPT-4 (for audio) as the primary identification service. If OpenAI returns a high confidence result (≥80%), we immediately return that identification to the user. 


<img width="897" height="508" alt="Screenshot 2025-10-01 at 22 18 29" src="https://github.com/user-attachments/assets/971c7a86-e686-48ec-b522-85a8f78e4378" />
<img width="1200" height="400" alt="opengraph-www-6a1b6ade0db9a308469bc50d50102b8e9970950423b37a5a2136d4c1f4a53860" src="https://github.com/user-attachments/assets/c92e17aa-7440-4824-a2a2-ecadee3f2c9f" />
However, when OpenAI's confidence is insufficient or the API fails entirely, we leverage specialized wildlife APIs as fallbacks: iNaturalist API for image identification (community-verified wildlife database) and BirdWeather API for audio identification (real-time BirdNET technology with confidence scores and location-based probability). This approach ensures we always return the most accurate identification possible by comparing results and choosing the highest confidence score. 
<br><br>
As a final fallback for development and testing, we return mock data when all APIs fail, maintaining a consistent user experience while providing real AI-powered identification in production. This architecture balances cost-effectiveness (OpenAI only when needed), accuracy (specialized APIs for wildlife), and reliability (multiple fallbacks) to deliver the best possible species identification for our Animal Explorer app.



## Sound Classification API -- ???
@xingge

## Animal Information Retrieval
Once the application has successfully classified the animal in question (via image/sound), the species name of the animal can be used to make a request to the [Wikipedia REST API](https://en.wikipedia.org/api/rest_v1/). The API can return a summary of that species' page or the entire HTML of the page which can be parsed for the desired information if the summary does not contain it. The summary API endpoint will contain a link to an image for that page, which can also be retrieved and displayed to the user.



# other apis and sdks and parts of the engine