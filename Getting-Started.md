Documentation on how to build and run your project. 


# 3rd Party Dependencies

- [Google Maps SDK](https://developers.google.com/maps/documentation/ios-sdk) ([GitHub link](https://github.com/googlemaps/ios-maps-sdk))
- [Google Directions API](https://developers.google.com/maps/documentation/directions/overview)
- Unity with AR foundation
- image classification:
  - [OpenAI API (Image)](https://platform.openai.com/docs/guides/images-vision?api-mode=responses)  
  - [iNaturalist API](https://www.inaturalist.org/pages/api+reference)
- sound classification (also start with Open API):
  - [OpenAI API (Audio)](https://platform.openai.com/docs/guides/audio)  
  - [NatureLM API](https://earthspecies.github.io/naturelm-audio-demo/) 
- [Wikipedia REST API for animal information](https://en.wikipedia.org/api/rest_v1/)


## Quick Start

Simulator: Select an iPhone simulator → Run (⌘R), The simulator can reach http://localhost:8000 directly. Physical device: Ensure the device and your laptop are on the same network. Set BACKEND_BASE_URL_DEBUG to your laptop’s LAN IP (e.g., http://192.168.1.20:8000).

Backend Setup
Install Dependencies

cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
Database Setup

# Install PostgreSQL with PostGIS  
brew install postgresql postgis  
brew services start postgresql  
# Create database  
createdb animal_explorer  
psql -d animal_explorer -c "CREATE EXTENSION IF NOT EXISTS postgis;"
For AWS RDS (Optional - Cloud Production):

Create RDS PostgreSQL instance in AWS Console
Configure security group to allow connections (port 5432)
Get RDS endpoint and credentials
Initialize: python3 init_rds_db.py
Test connection: python3 test_rds_connection.py
Environment Configuration

cp env.example .env
# Edit .env with your database URL and API keys
For AWS RDS, add to .env:

RDS_HOST=your-rds-endpoint.region.rds.amazonaws.com
RDS_PORT=5432
RDS_DATABASE=animal_explorer
RDS_USERNAME=your_db_username
RDS_PASSWORD=your_db_password
For AWS S3 (Required for media storage), add to .env:

AWS_ACCESS_KEY_ID=your_aws_access_key_here
AWS_SECRET_ACCESS_KEY=your_aws_secret_key_here
AWS_REGION=us-east-2
AWS_S3_BUCKET_NAME=teriyaki-chasers-wildlife-media
Run Backend

uvicorn app.main:app --reload --port 8000
Backend Development
# Install development dependencies
pip install alembic httpx black isort

# Run database migrations
alembic upgrade head

# Run tests
pytest

# Format code
black app/
isort app/