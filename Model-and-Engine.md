# Story Map
<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/d5a30f6a-95d5-46d1-bb12-6bfe4e5121d6" />

# Engine Architecture
<img width="900" height="430" alt="image" src="https://github.com/user-attachments/assets/9a9d28d5-1bba-4b7f-99c5-d34220178784" />
We built the engine to follow our story map end-to-end—Find/Observe → Route → Identify → Post/Interact—with the user device at the center and a lightweight main handler driving the UI (map, capture, route, AR, post). When we browse or filter sightings (Stage 1), the device calls our server, which queries the database for pins in the current bbox/time/species window and returns GeoJSON to render. If we want directions (Stage 2), the device requests a route from the maps SDK and, when AR is toggled, ARKit overlays arrows and the animal card at waypoints. When we post a sighting (Stage 4), the device sends it back to the server, which writes to the database, updates the gallery/XP, and enforces privacy so the map and dashboard stay in sync.

For identification (Stage 3), the device uploads an image or audio clip to the Server, which sends it to the OpenAI API for a first-pass classification. If the top score clears a threshold, the server returns a high-confidence top-k result; otherwise it cascades by modality to iNaturalist (image) or NatureLM (audio). If neither returns a usable candidate, the server falls back to Mock Data for demo/offline paths. Once a species is confirmed, the server fetches a factsheet from the Wikipedia REST API (or other sources), writes the sighting to the Database, and returns the species card to the device—unlocking flashcards, updating XP/levels, and enabling share/group flows from the story map. In short, control flows left-to-right through device → server → adapters, while data flows back as routes, pins, IDs, and info cards that drive the MVP and stretch experiences.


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