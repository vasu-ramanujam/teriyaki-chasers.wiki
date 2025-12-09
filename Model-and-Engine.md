# Story Map
<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/d5a30f6a-95d5-46d1-bb12-6bfe4e5121d6" />

# Engine Architecture
<img width="1000" height="550" alt="Teriyaki Chaser Architechture " src="https://github.com/user-attachments/assets/e9577f37-51e1-4e66-b917-6a644ac813ee" />
We built the engine to follow our story map end-to-end—Find/Observe → Route → Identify → Post/Interact—with the user device at the center and a lightweight main handler driving the UI (map, capture, route, AR, post). When we browse or filter sightings (Stage 1), the device calls our server, which queries the database for pins in the current bbox/time/species window and returns GeoJSON to render. If we want directions (Stage 2), the device requests a route from the maps SDK and, when AR is toggled, ARKit overlays arrows and the animal card at waypoints. When we post a sighting (Stage 4), the device sends it back to the server, which writes to the database, updates the gallery/XP, and enforces privacy so the map and dashboard stay in sync.

For identification (Stage 3), the device uploads an image or audio clip to the Server, which sends it to the OpenAI API for classification. If an animal can be identified with confidence, the server returns the English common name of that animal. Otherwise, a failure tag will be returned. Once a species is confirmed, the server fetches a factsheet from the Wikipedia REST API (or other sources), writes the sighting to the Database, and returns the species card to the device—unlocking flashcards, updating XP/levels, and enabling share/group flows from the story map. In short, control flows left-to-right through device → server → adapters, while data flows back as routes, pins, IDs, and info cards that drive the MVP and stretch experiences.

Corresponding source code: [Stage 1](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/backend/app/routers/sightings.py#L19-L132), [Stage 2](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/backend/app/routers/routing.py), [Stage 3](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/backend/app/routers/identify.py), [Stage 4](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/backend/app/routers/sightings.py#L134-L243).


## Routing Architecture
The application uses the [Swift MapKit module](https://developer.apple.com/documentation/mapkit/) to render the map and capture user interactions. Users select waypoints (animal sightings) by tapping on the map, which are collected and stored as geographic coordinates when other users upload sightings. Upon selecting multiple sightings (waypoints), the app calculates the optimal route and returns a polyline for each segment of the route. The app then overlays them on the map to visually represent the route between the selected waypoints. When the user chooses to "start navigation," another map view will load centered on the user's location that follows them as they move, updating the route to show the user directions in real time. Additionally, users can see step-by-step directions for their current route segment.

Corresponding source code:
* [Routing View Model](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/0ff228580c03e8577668b8b16b419b9994ae2899/ios/wildlifeFinder/wildlifeFinder/ViewModels/RouteViewModel.swift)
* [Function to generate a route](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/0ff228580c03e8577668b8b16b419b9994ae2899/ios/wildlifeFinder/wildlifeFinder/ViewModels/RouteViewModel.swift#L25-L56)
* [Helper models](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/0ff228580c03e8577668b8b16b419b9994ae2899/ios/wildlifeFinder/wildlifeFinder/Models/Route.swift)


## AR Kit
We are implementing the AR functionality using Unity with AR Foundation, which allows us to build once in Unity and deploy across both iOS and Android. Within our app, the navigation starts in a 2D map view where users can select a sighting pin. Once a pin is selected, the system displays the route similar to Google Maps, and a bottom button appears to switch into AR mode. When the user taps this option, the Unity engine activates the device camera and overlays the route directly onto the real-world surroundings using AR Foundation’s plane detection and anchors. As the user navigates, the AR system continuously tracks their position and orientation to ensure arrows and path markers remain aligned with the environment. Additionally, we implement a flashcard functionality: at pre-defined GPS or visual anchor points along the route, AR Foundation triggers an overlay card that provides extra information or context about the sighting. This ensures users not only navigate intuitively but also engage with educational or contextual content in real time. Our AR engine interacts directly with the mapping module (for live route data) and the UI module (for displaying the toggle button and flashcards), ensuring a smooth switch between map and AR navigation modes.

[Corresponding source code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/0ff228580c03e8577668b8b16b419b9994ae2899/ios/wildlifeFinder/wildlifeFinder/Views/ARView.swift)

## Animal Classification
<img width="606" height="411" alt="openai architecture" src="https://github.com/user-attachments/assets/fcb3ea8e-7cde-4ef8-afe0-6ddbeb899283" />

Our image/audio identification system uses up-to-date LLM to ensure reliable species identification. The workflow begins by sending user-uploaded images or audio files to OpenAI's GPT-4 API as the primary identification service. If OpenAI returns a confident result, we immediately return that identification to the user.
<br>
If the LLM identification fails, we return a failure tag to inform the frontend, maintaining a consistent user experience while providing real AI-powered identification in production. This architecture balances cost-effectiveness (OpenAI only when needed), accuracy (combine both image and audio identification), and reliability (fallback) to deliver the best possible species identification for our Animal Explorer app.

[Corresponding source code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/backend/app/routers/identify.py)

## Animal Information Retrieval
Once the application has successfully classified the animal in question (via image/sound), the species name of the animal can be used to make a request to the [Wikipedia REST API](https://en.wikipedia.org/api/rest_v1/). The API can return a summary of that species' page or the entire HTML of the page which can be parsed for the desired information if the summary does not contain it. The summary API endpoint will contain a link to an image for that page, which can also be retrieved and displayed to the user.

[Corresponding source code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/backend/app/routers/species.py)