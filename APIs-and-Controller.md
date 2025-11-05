## Table of Contents
1. [Custom API endpoints](#custom-api-endpoints)
   - [Auth](#auth)
   - [User](#user)
   - [Species](#species)
   - [Sightings](#sightings)
   - [Identify](#identify)
   - [Search/Explore](#searchexplore)
2. [Third-Party APIs](#third-party)

---

### Custom API endpoints

#### Auth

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
| total_sightings| Int | User’s total number of sightings |
| total_species  | Int    | total number of species the user has sighted |
| flashcards        | List[FlashcardInfo] | FlashcardInfo for every sighted species |

---

#### Species

**GET /v1/species/{id}**  
Get details of a species  

**Response Fields**
| Key           | Type   | Description |
| :---          | :---   | :--- |
| species       | String | Scientific name |
| english_name  | String | English/common name |
| description   | String | Description of the species |
| other_sources | Array  | Links to other references |

---

**GET /v1/species/{id}/img**  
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

#### Sightings

**GET /v1/sightings**  
Filter and list sightings by map area/species/time, etc.  

**Request Parameters**
| Key         | Container | Type   | Description |
| :---        | :---      | :---   | :--- |
| area        | JSON      | String | Map area identifier |
| species_id  | JSON      | Int    | Species ID filter |
| start_time  | JSON      | String | Filter start time |
| end_time    | JSON      | String | Filter end time |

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
| observer    | String | Observer name or ID |

---

**POST /v1/sightings**  
Create a new sighting record  

**Request Parameters**
| Key         | Container | Type   | Description |
| :---        | :---      | :---   | :--- |
| species_id  | JSON      | Int    | ID of the species observed |
| location    | JSON      | String | Location of sighting |
| time        | JSON      | String | Time of sighting |
| notes       | JSON      | String | Optional notes |

---

**PATCH /v1/sightings/{id}**  
Edit a sighting (author only)  

**Request Parameters**
| Key         | Container | Type   | Description |
| :---        | :---      | :---   | :--- |
| location    | JSON      | String | Updated location |
| time        | JSON      | String | Updated time |
| notes       | JSON      | String | Updated notes |

---

**DELETE /v1/sightings/{id}**  
Delete a sighting (author or admin only)  

**Request Parameters**
- None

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
