## Table of Contents
1. [Custom API endpoints](#custom-api-endpoints)
   - [Auth](#auth)
   - [User](#user)
   - [Species](#species)
   - [Sightings](#sightings)
   - [Identify](#identify)
   - [Search/Explore](#searchexplore)
   - [Routing](#routing)
2. [Third-Party APIs](#third-party)

---

### Custom API endpoints

#### Auth (not implemented)

**POST /v1/auth/register**  
Register a new account, return user info and tokens  

**Request Parameters**
| Key      | Container | Type   | Description |
| :---     | :---      | :---   | :--- |
| username | JSON      | String | Username the user has chosen |
| password | JSON      | String | Password the user has chosen |

---

**POST /v1/auth/login**  
Log in to obtain an access token and refresh token  

**Request Parameters**
| Key      | Container | Type   | Description |
| :---     | :---      | :---   | :--- |
| username | JSON      | String | The user’s username |
| password | JSON      | String | The user’s password |

---

**POST /v1/auth/refresh**  
Use a refresh token to obtain a new access token  

**Request Parameters**
| Key           | Container | Type   | Description |
| :---          | :---      | :---   | :--- |
| refresh_token | JSON      | String | Refresh token provided during login |

---

#### User

**GET /v1/user/{user_id}**  
Get user’s dashboard information  

**Response Fields**
| Key          | Type   | Description |
| :---         | :---   | :--- |
| username| String | user's unique display name / username |
| total_sightings| Int | User’s total number of sightings |
| total_species  | Int    | total number of species the user has sighted |
| flashcards        | List[FlashcardInfo] | FlashcardInfo for every sighted species |


---

#### Species


**GET /v1/species/**  
Gets species from search query  

**Response Fields**
| Key           | Type   | Description |
| :---          | :---   | :--- |
| items       | [Species] | list of Species objects that matches the query |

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

---

**GET /v1/species/autocomplete**  
Autocomplete suggestions for species names by prefix  

**Request Parameters**
| Key       | Container | Type   | Description |
| :---      | :---      | :---   | :--- |
| query     | JSON      | String | Partial species name typed by user |

**Response**
- Array of matching species names

---

**GET /v1/species/{species_name}/image**  
Returns Wiki image link for a species  

**Response Fields**
| Key           | Type   | Description |
| :---          | :---   | :--- |
| link       | String | link to Wikipedia image of species |

---

#### Sightings

**POST /v1/sightings/**  
Filter and list sightings by map area/species/time, etc.  

**Request Parameters**
| Key         | Container | Type   | Description |
| :---        | :---      | :---   | :--- |
| area        | JSON      | String | Map area identifier |
| species_id  | JSON      | Int    | Species ID filter |
| start_time  | JSON      | String | Filter start time |
| end_time    | JSON      | String | Filter end time |
| username    | JSON      | String | Filter by username |

---

**GET /v1/sightings/{id}**  
Get details of a single sighting  

**Response Fields**
| Key         | Type   | Description |
| :---        | :---   | :--- |
| id          | Int    | Sighting ID |
| species     | String | Species observed |
| location    | String | Location of sighting |
| time        | String | Time of sighting |
| username    | String | username of poster |
| is_private    | Bool | whether sighting is posted privately |
| caption    | String | caption posted by user |
| media_url    | String | string URL to sighting image |
| audio_url    | String | string URL to sighting audio |

---

**POST /v1/sightings/create**  
Create a new sighting record  

**Request Parameters**
| Key         | Container | Type   | Description |
| :---        | :---      | :---   | :--- |
| species_id  | JSON      | Int    | ID of the species observed |
| lat    | JSON      | Float | latitude of sighting location|
| lon    | JSON      | Float | longitude of sighting location|
| is_private |JSON   | Bool | whether sighting is posted privately |
| username |JSON   | String | username of poster |
| caption |JSON   | String | caption posted by user |
| photo       | JSON      | String | Name of the image uploaded to sighting |
| audio       | JSON      | String | Name of the audio uploaded to sighting |



---

#### Identify

**POST /v1/identify/photo**  
Request a pre-signed upload URL (returns label and wiki_data)  

**Request Parameters**
| Key       | Container | Type   | Description |
| :---      | :---      | :---   | :--- |
| filename  | JSON      | String | Name of the image to upload |

**Response**
- `label` – Animal name  
- 'species_id' - Species ID for database
- `wiki_data` – Wikipedia summary, image, and other resources 

---

**POST /v1/identify/audio**  
Request a pre-signed upload URL (returns label and wiki_data)  

**Request Parameters**
| Key       | Container | Type   | Description |
| :---      | :---      | :---   | :--- |
| filename  | JSON      | String | Name of the audio file to upload |

**Response**
- `label` – Animal name  
- 'species_id' - Species ID for database
- `wiki_data` – Wikipedia summary, image, and other resources 

---

#### Search / Explore

**GET /v1/search**  
Unified search (species/users/sightings)  

**Request Parameters**
| Key     | Container | Type   | Description |
| :---    | :---      | :---   | :--- |
| query   | JSON      | String | Search string |

---

**GET /v1/areas/{tile_id}/top-species**  
Get the most common species in a given area  

**Request Parameters**
| Key       | Container | Type   | Description |
| :---      | :---      | :---   | :--- |
| timeframe | JSON      | String | Optional timeframe for live sightings |

---

**GET /v1/species/{id}/heatmap**  
Return live spatial density heatmap data for the species  

**Request Parameters**
| Key       | Container | Type   | Description |
| :---      | :---      | :---   | :--- |
| timeframe | JSON      | String | Optional timeframe for density map |

---

#### Routing


**POST /v1/routing/**  
Creates a route from start to endpoint

**Request Parameters**
| Key       | Container | Type   | Description |
| :---      | :---      | :---   | :--- |
| start | JSON      | String | start routepoint of latitude and longitude |
| end | JSON      | String | end routepoint of latitude and longitude |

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

