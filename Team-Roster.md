Team Roster: 
A list of team members and each member's contribution. 
You may simply list each member's full name for now, reserving the contribution description for the end of the term. [Sample Team Roster wiki](https://github.com/UM-EECS-441/stock-sentiments/wiki/Team-Contributions)

Alvin Jiang:
I primarily dealt with the implementation of Augmented Reality (AR) for our Swift frontend. This involved integration with our Directions and other frontend components to create features such as AR directions (displayed as a breadcrumb trail), an informative view of animals while in AR mode, and real-time updates, such as proximity to waypoints and arrow updates. I also helped with the initial UX wireframes, which heavily inspired the final design (in particular, AR mode and the animal identification process).

Xingge Li

Ran Qiu: I contributed to the development of our backend infrastructure, with a primary focus on building reliable species-identification services. I implemented both the image- and audio-based recognition pipelines using the OpenAI API, ensuring consistent output formats and robust error handling for downstream components. I also designed and integrated our Wikipedia-query module, enabling the backend to automatically fetch validated animal images and structured species information to support the app’s educational features.

Edgar(Zicong) Zhang:<br>
I led initial backend development, setting up the Flask framework and a local PostgreSQL database with mock data for initial API testing. I implemented the view sightings API with custom filtering and the post sightings API handling user-specific data (species identification, GPS coordinates, timestamps, etc.). As the project evolved, I migrated the system to AWS RDS for database storage (species and sightings databases) and AWS S3 for image and audio storage, enabling multi-user data storage and access.

Owen Davis

Xiaolan Zhou: I mainly focused on adding end-to-end audio and image–based species identification and on connecting the iOS app to the backend APIs so that media, sightings, and maps stayed in sync. On the backend, I extended schemas and routers to support optional media URLs for photos and audio, added species management to ensure canonical species records and lookups, refreshed seed data with updated production samples, and wrote a cleanup script to remove sightings without media files. On the iOS frontend, I built a unified REST API service layer, integrated media fields throughout the app to display photos and audio recordings, implemented audio capture with recording UI and permissions, and added image capture with a photo picker. I built PostFlowView for posting sightings with species identification using photos, audio, or both, including species search before posting. I also enhanced SightingMapView to load real data in a 24-hour window, display all sightings with media, and improve location handling so the map auto-centers and locks based on live GPS. Finally, I wrote setup and run documentation to streamline onboarding.

Ishika Gupta:
I led the initial AR debugging setup and conducted multiple usability tests and demos that shaped early design decisions. I researched sound and image-identification databases and evaluated AR APIs to determine the most feasible technical path. In team meetings, I contributed to designing the frontend schema and aligning it with feature and backend requirements. Throughout the project, I helped drive clear communication by contributing to presentations, documenting progress, and ensuring deadlines were met, strengthening both our workflow and final deliverables.

Vasu Ramanujam