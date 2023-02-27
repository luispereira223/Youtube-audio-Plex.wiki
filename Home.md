# Hi everyone! This is my first repo and wanted to share this project I've been working on. 
### Feel free to update this code to your liking and let me know your thoughts on it

# What does this repo do?
Quite simply, this repo Downloads music from youtube and sends it to your plex Music Media server to listen to
This repo also automatically adds metadata to audio files using musicbrainz and Spotify api. 


### Things You Need

Youtube V3 Data API -> [Click here](https://console.cloud.google.com/apis/library/youtube.googleapis.com?)

Spotify API (Client ID & Client Secret) -> [Click here](https://developer.spotify.com/)

Plex pass (**payment required** - only needed if you want to use their music app)

Linux based OS - current one I am using is Debian GNU/Linux Version 11 (bullseye)

**Free alternative to Plex pass:**

Navidrome for docker 


### Server setup 

If you are completely new to this like I was, I recommend installing 
OpenMediaVault - Used for filesharing on your LAN

Docker - for running the application

Portainer - Used to manager your docker containers (managing multiple applications)


### How can I install Portainer, Plex/Navidrome, Openmediavault and Docker?

Watch this video for OpenMediaVault, Docker and Portioner install -> [Click here](https://www.youtube.com/watch?v=ZLa5NGPKQv0&ab_channel=DBTech)
The video is outdated but the steps are relatively the same 

For plex watch this video -> [Click here](https://www.youtube.com/watch?v=F7WveUXlBEY)
it has the same concepts of Navidrome

Lastly you will also need to port forward in order to access your music outside your Lan
There are many videos on how to do this on youtube so you can check it there


###  - **IMPORTANT EDITING THE MAIN.PY FILE** - 

In order for this to work you need to change some details on main.py




