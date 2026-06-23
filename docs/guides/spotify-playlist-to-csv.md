# Export a Spotify Playlist to CSV

A common task is to export the details of a Spotify playlist to a spreadsheet format like CSV. This recipe demonstrates how to fetch a playlist using `SpotifyClient.get_playlist` and write its tracks' name, artist, album, and duration to a CSV file using Python's standard `csv` module.

```python
import csv
# Assuming 'client' is an authenticated SpotifyClient instance
# and PLAYLIST_ID is defined, e.g.:
# from spotipy import SpotifyClient
# client = SpotifyClient(client_id="YOUR_CLIENT_ID", client_secret="YOUR_CLIENT_SECRET", redirect_uri="YOUR_REDIRECT_URI")
# client.auth_manager = spotipy.oauth2.SpotifyOAuth(...) # Or other authentication
# PLAYLIST_ID = "37i9dQZF1DXcBWIGoYBM5M" # Example: Today's Top Hits

playlist = client.get_playlist(PLAYLIST_ID)

with open("playlist.csv", "w", newline="", encoding="utf-8") as csvfile:
    writer = csv.writer(csvfile)
    writer.writerow(["name", "artist", "album", "duration_ms"])

    for item in playlist["tracks"]["items"]:
        track = item["track"]
        if track: # Ensure track is not None (e.g., local files)
            writer.writerow([
                track["name"],
                track["artists"][0]["name"] if track["artists"] else "Unknown Artist",
                track["album"]["name"],
                track["duration_ms"]
            ])

print("Playlist exported to playlist.csv")
```

This snippet fetches the playlist and iterates through its tracks, writing the relevant details to `playlist.csv`. Remember to replace `PLAYLIST_ID` with the actual ID of the playlist you wish to export.
