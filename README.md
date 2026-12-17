# Spotify Top Tracks
 
A Python command-line app that searches for an artist and returns their top 10 tracks using the Spotify Web API.
 
## How It Works
 
- Authenticates with Spotify using the OAuth 2.0 Client Credentials flow
- Searches for the artist by name and returns the closest match
- Fetches and prints the artist's top 10 tracks
- Keeps API credentials out of the code with environment variables
 
## Tech Stack
 
Python, Spotify Web API, Requests, python-dotenv
 
## Run Locally
 
1. Create an app in the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) to get a client ID and secret.
2. Add them to a `.env` file in the project folder:
 
```
CLIENT_ID=your_client_id
CLIENT_SECRET=your_client_secret
```
 
3. Install the dependencies and run the app:
 
```bash
pip install requests python-dotenv
python main.py
```
 
