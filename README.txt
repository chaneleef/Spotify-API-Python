Spotify Top Tracks

A Python app that pulls an artist's top 10 tracks straight from the Spotify API — type in an artist, get their most popular songs back.

Why I built it:
I wanted hands-on practice with OAuth and working against a real, well-documented public API before tackling anything more complex.
Spotify's API is a great sandbox for that — authentication, querying, and parsing JSON responses all in one small project.

What it does:
Takes an artist name as input
Authenticates with the Spotify API
Returns that artist's top 10 tracks


Built with:
Python
Spotify Web API


What I learned:
Setting up OAuth authentication and handling API credentials securely
Parsing and working with JSON responses from a real-world API
[Add: anything you ran into — rate limits, handling artists with ambiguous names, etc.]


Running it:
bashgit clone https://github.com/chaneleef/Spotify-API-Python.git
cd Spotify-API-Python
pip install -r requirements.txt
python main.py

You'll need your own Spotify API credentials — set them as environment variables, don't commit them. [Add specific env var names/setup steps]
