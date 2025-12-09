## Table of Contents
1. [Custom API endpoints](#custom-api-endpoints)
   - [User](#user)
   - [Species](#species)
   - [Sightings](#sightings)
   - [Identify](#identify)
   - [Search/Explore](#search--explore)
   - [Validate](#validate)
   - [Routing](#routing)
2. [Third party APIs](#third-party-apis)
3. [Subsystems](#subsystems)

---

### Custom API endpoints

#### User

**GET /v1/user/{username}**  
Get user’s dashboard information  

**Response Fields**
| Key          | Type   | Description |
| :---         | :---   | :--- |
| username| String | user's unique display name / username |
| total_sightings| Int | User’s total number of sightings |
| total_species  | Int    | total number of species the user has sighted |
| flashcards        | List[FlashcardInfo] | FlashcardInfo for every sighted species |

[Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/backend/app/routers/user.py#L11-L63)
[Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/ios/wildlifeFinder/wildlifeFinder/Services/APIService.swift#L225-L233)

---

#### Species


**GET /v1/species/**  
Gets species from search query  

**Response Fields**
| Key           | Type   | Description |
| :---          | :---   | :--- |
| items       | [Species] | list of Species objects that matches the query |

[Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/backend/app/routers/species.py#L128-L141)
[Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/ios/wildlifeFinder/wildlifeFinder/Services/APIService.swift#L237-L248)

---

**GET /v1/species/id/{species_id}**  
Get a species given its ID

**Response Fields**
| Key           | Type   | Description |
| :---          | :---   | :--- |
| id       | Int | species ID as stored in database |
| common_name  | String | English/common name |
| scientific_name  | String | Scientific name |
| habitat  | String | habitat of the species |
| diet  | String | diet of the species |
| behavior  | String | behavior of the species |
| description   | String | Description of the species |
| other_sources | Array  | Links to other references |
| created_at  | DateTime | when the species object was created |

[Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/backend/app/routers/species.py#L143-L151)
[Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/ios/wildlifeFinder/wildlifeFinder/Services/APIService.swift#L250-L254)

---

**GET /v1/species/{id}**  
Get details and image of a species  

**Response Fields**
| Key           | Type   | Description |
| :---          | :---   | :--- |
| species       | String | Scientific name |
| english_name  | String | English/common name |
| description   | String | Description of the species |
| other_sources | Array  | Links to other references |
| main_image | string  | Image URL |

[Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/backend/app/routers/species.py#L153-L176)
[Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/ios/wildlifeFinder/wildlifeFinder/Services/APIService.swift#L163-L167)

---

**GET /v1/species/{species_name}/image**  
Returns Wiki image link for a species  

**Response Fields**
| Key           | Type   | Description |
| :---          | :---   | :--- |
| link       | String | link to Wikipedia image of species |

[Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/backend/app/routers/species.py#L178-L184)
[Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/ios/wildlifeFinder/wildlifeFinder/Services/APIService.swift#L216-L222)

---

#### Sightings

### Get Sighting Details

Retrieves detailed information about a specific sighting by ID.

**Implementation:** [Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/backend/app/routers/sightings.py#L19-L50)
[Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/ios/wildlifeFinder/wildlifeFinder/Services/APIService.swift#L284-L288)

**Endpoint:** `GET /v1/sightings/{sighting_id}`

**Request Parameters**

| Key         | Container | Type   | Description           |
| ----------- | --------- | ------ | --------------------- |
| sighting_id | URL       | string | Unique sighting ID    |

**Returns**

| Key        | Container | Type    | Description                                    |
| ---------- | --------- | ------- | ---------------------------------------------- |
| id         | JSON      | int     | Sighting ID                                    |
| species    | JSON      | string  | Scientific name of species observed            |
| location   | JSON      | string  | Location in "lat,lon" format                   |
| time       | JSON      | string  | Time of sighting in ISO format                 |
| username   | JSON      | string  | User's display name                            |
| is_private | JSON      | boolean | Whether the post is private or public          |
| caption    | JSON      | string  | Optional caption for the sighting              |
| media_url  | JSON      | string  | Optional S3 URL for image                      |
| audio_url  | JSON      | string  | Optional S3 URL for audio                      |

**Response Codes**

| Code | Description          |
| ---- | -------------------- |
| 200  | Success              |
| 404  | Sighting not found   |
| 500  | Server error         |

**JSON Example**

```json
{
  "id": 123456,
  "species": "Turdus migratorius",
  "location": "42.2808,-83.7430",
  "time": "2024-01-15T10:30:00Z",
  "username": "wildlife_enthusiast",
  "is_private": false,
  "caption": "Spotted in the park this morning!",
  "media_url": "https://s3.amazonaws.com/bucket/sightings/photos/...",
  "audio_url": null
}
```

---

### Get Filtered Sightings

Retrieves sightings filtered by area, species, time range, and/or username.

**Implementation:** [Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/backend/app/routers/sightings.py#L52-L132)
[Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/ios/wildlifeFinder/wildlifeFinder/Services/APIService.swift#L262-L282)

**Endpoint:** `POST /v1/sightings/`

**Request Parameters**

| Key         | Container | Type    | Description                                    |
| ----------- | --------- | ------- | ---------------------------------------------- |
| area        | JSON      | string  | Bounding box: "west,south,east,north"          |
| species_id  | JSON      | int     | Filter by species ID                           |
| start_time  | JSON      | string  | Start time in ISO format                       |
| end_time    | JSON      | string  | End time in ISO format                         |
| username    | JSON      | string  | Filter by username                             |

At least one filter parameter must be provided. Results are ordered by most recent and limited to 100 sightings.

**Returns**

| Key    | Container | Type            | Description                    |
| ------ | --------- | --------------- | ------------------------------ |
| items  | JSON      | List[Sighting]  | List of matching sightings     |

**Response Codes**

| Code | Description          |
| ---- | -------------------- |
| 200  | Success              |
| 400  | Invalid parameters   |
| 500  | Server error         |

**JSON Example**

```json
{
  "items": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "species_id": 1,
      "lat": 42.2808,
      "lon": -83.7430,
      "taken_at": "2024-01-15T10:30:00Z",
      "is_private": false,
      "username": "wildlife_enthusiast",
      "media_thumb_url": "https://s3.amazonaws.com/...",
      "media_url": "https://s3.amazonaws.com/...",
      "caption": "Spotted in the park!",
      "created_at": "2024-01-15T10:30:00Z"
    }
  ]
}
```

---


### Create Sighting

Creates a new wildlife sighting with optional photo and audio media.

**Implementation:** [Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/backend/app/routers/sightings.py#L134-L243)
[Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/ios/wildlifeFinder/wildlifeFinder/Services/APIService.swift#L378-L414)

**Endpoint:** `POST /v1/sightings/create`

**Request Parameters**

| Key        | Container      | Type    | Description                                    |
| ---------- | -------------- | ------- | ---------------------------------------------- |
| species_id | Multipart Form | int     | ID of the species                              |
| lat        | Multipart Form | float   | Latitude                                       |
| lon        | Multipart Form | float   | Longitude                                      |
| is_private | Multipart Form | boolean | Whether the sighting is private (default: false) |
| username   | Multipart Form | string  | User's display name                            |
| caption    | Multipart Form | string  | Optional caption for the sighting              |
| photo      | Multipart Form | File    | Optional image file (JPG, PNG)                 |
| audio      | Multipart Form | File    | Optional audio file (WAV, MP3)                |

At least one media file (photo or audio) is required. Media files are uploaded to AWS S3 or stored locally if S3 is not configured.

**Returns**

| Key         | Container | Type    | Description                                    |
| ----------- | --------- | ------- | ---------------------------------------------- |
| id          | JSON      | string  | Unique sighting ID                             |
| species_id  | JSON      | int     | Species ID                                    |
| lat         | JSON      | float   | Latitude                                      |
| lon         | JSON      | float   | Longitude                                     |
| taken_at    | JSON      | string  | Time when sighting was taken                   |
| is_private  | JSON      | boolean | Whether the sighting is private                |
| username    | JSON      | string  | User's display name                            |
| caption     | JSON      | string  | Optional caption                               |
| media_url   | JSON      | string  | S3 URL for image (if provided)                 |
| audio_url   | JSON      | string  | S3 URL for audio (if provided)                 |
| created_at  | JSON      | string  | Timestamp when sighting was created            |

**Response Codes**

| Code | Description          |
| ---- | -------------------- |
| 200  | Success              |
| 400  | Invalid parameters   |
| 404  | Species not found    |
| 500  | Server error         |

**JSON Example**

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "species_id": 1,
  "lat": 42.2808,
  "lon": -83.7430,
  "taken_at": "2024-01-15T10:30:00Z",
  "is_private": false,
  "username": "wildlife_enthusiast",
  "caption": "Beautiful morning sighting!",
  "media_url": "https://s3.amazonaws.com/bucket/sightings/photos/uuid_filename.jpg",
  "audio_url": null,
  "created_at": "2024-01-15T10:30:00Z"
}
```



---

#### Identify

**POST /v1/identify/photo**  
Identifies wildlife species from an uploaded image using AI (GPT-4o vision model).

**Request Format** 
multipart/form-data

**Request Parameters**
| Key       | Container     | Type   | Description |
| :---      | :---          | :---   | :--- |
| photo     | Multipart Form| File   | Image file to identify (JPG, PNG) |

**Response**
- `label` – Animal name  
- `species_id` - Species ID for database
- `wiki_data` – Wikipedia summary, image, and other resources 
   - `wiki_data.english_name` - English/common name from Wikipedia
   - `wiki_data.description` - Species description from Wikipedia
   - `wiki_data.other_sources` - Links to Wikipedia page and Wikidata (if available)
   - `wiki_data.main_image` - URL to Wikipedia image

[Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/backend/app/routers/identify.py#L174-L194)
[Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/ios/wildlifeFinder/wildlifeFinder/Services/APIService.swift#L311-L329)

---

**POST /v1/identify/audio**  
Identifies wildlife species from an uploaded audio recording using AI (GPT-4o-audio-preview model).

**Request Parameters**
| Key       | Container | Type   | Description |
| :---      | :---      | :---   | :--- |
| audio  | Multipart Form      | File | Audio file to identify (WAV, MP3, or other audio formats) |

**Response**
- `label` – Animal name  
- `species_id` - Species ID for database
- `wiki_data` – Wikipedia summary, image, and other resources 
   - `wiki_data.english_name` - English/common name from Wikipedia
   - `wiki_data.description` - Species description from Wikipedia
   - `wiki_data.other_sources` - Links to Wikipedia page and Wikidata (if available)
   - `wiki_data.main_image` - URL to Wikipedia image

[Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/backend/app/routers/identify.py#L197-L228)
[Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/ios/wildlifeFinder/wildlifeFinder/Services/APIService.swift#L331-L349)

---

**POST /v1/identify/photo-audio**  
Identifies wildlife species using both image and audio.

**Request Format** 
multipart/form-data (files are uploaded as binary data)

**Request Parameters**
| Key       | Container | Type   | Description |
| :---      | :---      | :---   | :--- |
| photo  | Multipart Form      | File | Image file to identify (JPG, PNG) |
| audio  | Multipart Form      | File | Audio file to identify (WAV, MP3)|

**Response**
Formatted in JSON
- `label` – Animal name  
- `species_id` - Species ID for database
- `wiki_data` – Wikipedia summary, image, and other resources 
   - `wiki_data.english_name` - English/common name from Wikipedia
   - `wiki_data.description` - Species description from Wikipedia
   - `wiki_data.other_sources` - Links to Wikipedia page and Wikidata (if available)
   - `wiki_data.main_image` - URL to Wikipedia image

[Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/backend/app/routers/identify.py#L231-L277)

[Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/ios/wildlifeFinder/wildlifeFinder/Services/APIService.swift#L351-L375)

---

#### Validate

**POST /v1/animalsearch/validate-name**  
Return whether the animal name that user is searching is validate 

**Request Parameters**
| Key    | Type   | Description |
| :---    | :---   | :--- |
| name      | String | Animal name that user is searching |

**Response**
- `name` – Animal name that user is searching
- `is_valid ` – True if it's a valid animal name, false if not

[Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/backend/app/routers/animalsearch.py#L88-L100)

[Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/ios/wildlifeFinder/wildlifeFinder/Services/APIService.swift#L424-L437)

---

#### Routing


**POST /v1/routing/**  
Creates a route from start to endpoint

**Request Parameters**
| Key       | Container | Type   | Description |
| :---      | :---      | :---   | :--- |
| start | JSON      | String | start routepoint of latitude and longitude |
| end | JSON      | String | end routepoint of latitude and longitude |

[Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/backend/app/routers/routing.py#L44-L76)
[Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/ios/wildlifeFinder/wildlifeFinder/Services/APIService.swift#L293-L309)

---

**GET /v1/routing/sightings-near**  
Find sightings near a route

**Response Parameters**
| Key       | Container | Type   | Description |
| :---      | :---      | :---   | :--- |
| items | JSON      | SightingNearRoute | list of sightings near route |


**SightingNearRoute (nested JSON)**
| Key       | Container | Type   | Description |
| :---      | :---      | :---   | :--- |
| sighting_id | JSON      | String | ID of sighting |
| species_id | JSON      | String | ID of species in sighting |
| lat | JSON      | Float | latitude of sighting |
| lon | JSON      | Float | longitude of sighting |
| detour_cost | JSON      | Int | cost of taking detour to sighting |

[Corresponding Code](https://github.com/vasu-ramanujam/teriyaki-chasers/blob/master/backend/app/routers/routing.py#L78-L135)

---
### Third party APIs

####  OpenAI Text API

##### <https://platform.openai.com/docs/api-reference/chat>

Sends text to OpenAI's GPT-4o-mini model for animal name validation. Used in `/v1/animal-search/validate-name` endpoint.

**Model Used:** `gpt-4o-mini`

#### Wikipedia REST API

##### <https://www.mediawiki.org/wiki/API:REST_API>

Sends species name to Wikipedia API and returns species information including description, image, and external links. Used to enrich species data in the application.

---

### Subsystems
The iOS portion of our app integrates with the following platform subsystems to manage hardware interactions and system services:  
1. [ARKit](https://developer.apple.com/documentation/arkit/): Manages the localization and camera of the device and handles coordinate conversion between GPS data and the AR space. Uses the Coordinator class to listen for state changes. Mainly used to initialize an ARGeoTrackingConfiguration that returns one of the following states (notAvailable, initializing, localized) that will determine what gets displayed in the ARView.
2. [CoreLocation](https://developer.apple.com/documentation/corelocation): Provides raw GPS coordinates for the current device. Used to calculate distance to next waypoint and compass bearing (arrow) calculations. The app polls `LocationManagerViewModel` for current coordinates. Returns `CLLocationCoordinate2D` and 'CLLocationDirection' object.
3. [RealityKit](https://developer.apple.com/documentation/realitykit/): Handles the rendering of 3D assets, such as waypoints or text entities and physics interactions. The app subscribes to the SceneEvents.Update event, which runs once per frame (60fps). It returns a "Frame Updated" signal that will be used to compute changes, such as arrow rotation.
4. [MapKit](https://developer.apple.com/documentation/mapkit/mapkit-for-swiftui): Provides directions given a path (of waypoints). Used to generate a route in Map mode and create breadcrumbs to help users navigate to the next waypoint in AR mode.

