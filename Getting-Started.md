Documentation on how to build and run your project. 
List and provide a link to all 3rd-party tools, libraries, SDKs, and/or APIs your project will rely on directly
don't need to list libraries that will be installed automatically as dependencies when installing the libraries you rely on directly. 
List both front-end and back-end dependencies. [Sample Getting Started wiki](https://github.com/videolan/vlc-ios)

## To Do before Assignment Submission 10/2 6PM:

- [x] fix User Database card on Trello
- [x] add sprints to Trello cards
- [x] add users based on teams to trello cards
- [ ] add API / controller information 
- [ ] Model and Engine: add AR information

# 3rd Party Dependencies

- [Google Maps SDK](https://developers.google.com/maps/documentation/ios-sdk) ([GitHub link](https://github.com/googlemaps/ios-maps-sdk))
- [Google Directions API](https://developers.google.com/maps/documentation/directions/overview)
- **INSERT: SDK used for AR**
- image classification:
  - [OpenAI API (Image)](https://platform.openai.com/docs/guides/images-vision?api-mode=responses)  
  - [iNaturalist API](https://www.inaturalist.org/pages/api+reference)
- sound classification (also start with Open API):
  - [OpenAI API (Audio)](https://platform.openai.com/docs/guides/audio)  
  - [NatureLM API](https://earthspecies.github.io/naturelm-audio-demo/) 
- [Wikipedia REST API for animal information](https://en.wikipedia.org/api/rest_v1/)


## Quick Start

### Backend Setup

1. **Install Dependencies**
   ```bash
   cd backend
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. **Database Setup**
   ```bash
   # Install PostgreSQL with PostGIS
   brew install postgresql postgis
   brew services start postgresql
   
   # Create database
   createdb animal_explorer
   psql -d animal_explorer -c "CREATE EXTENSION IF NOT EXISTS postgis;"
   ```

3. **Environment Configuration**
   ```bash
   cp env.example .env
   # Edit .env with your database URL and API keys
   ```

4. **Run Backend**
   ```bash
   uvicorn app.main:app --reload --port 8000
   ```

### Backend Development
```bash
# Install development dependencies
pip install alembic httpx black isort

# Run database migrations
alembic upgrade head

# Run tests
pytest

# Format code
black app/
isort app/
```

