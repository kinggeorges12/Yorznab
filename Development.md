# Roadmap
0. Cache list of wanted from sonarr radarr jellyseerr to make a dashboard page or add to feeds
1. ** Feeds links to movies or TV should open a search frame with listings of the original movie/TV search parameter from Sonarr/Radarr.
2. ** Downloading/grabbing from qbit allowed directly from movie/TV page of the feed. Also link to the actual feed location like it does now.
3. Move qbit-watchdog functions to Downloads tab: check for torrents that are at 0 downloaded, send delete command to Arr. Also allow seeing which feed and qbit entry for each grabbed torrent.
4. New Downloads tab function: Tags config to automatically tag torrents with tracker_tags based on torrent name.
5. Logs section in portal to view system logs from docker.

# Minor
1. When configuring app integrations, users enter the URL then are provided with a link to open the API settings for that app. It should dynamically update, starting from the default localhost:port/settings/general and then after entering a url, updates to the new url location.
2. Test the qBittorrent search to retrieve available tags and provide those as suggestions in the YAML Editor