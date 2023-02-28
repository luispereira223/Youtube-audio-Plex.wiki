# Discord chat based spotify audio downloader and media player. 

***

![preview2](https://user-images.githubusercontent.com/92952654/221983898-4c298421-b892-4ef4-bcbf-2e0330ba244d.png)

### Feel free to update this code to your liking and let me know your thoughts on it









# What does this repo do?
Quite simply, this repo Downloads music based on discord chat input from youtube and sends it to your plex Music Media server to listen to
This repo also automatically adds metadata to audio files using musicbrainz and Spotify api. 


### Things You Need

Youtube V3 Data API -> [Click here](https://console.cloud.google.com/apis/library/youtube.googleapis.com?)

Spotify API (Client ID & Client Secret) -> [Click here](https://developer.spotify.com/)

Plex pass (**payment required** - only needed if you want to use their music app)

Linux based OS - current one I am using is Debian GNU/Linux Version 11 (bullseye)

Discord Bot 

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
There are many videos on how to do this on YouTube so you can check it there


## How can I install the docker file?

Go to the directory of the files you downloaded and type in this code
`docker build -t name .`


##   - **IMPORTANT EDITING THE MAIN.PY FILE** - 

 In order for this to work you need to change some details on main.py

 open it and find the # comments on what to change


## How to use the bot?

Go to the discord channel in which your bot is setup and to download an audio, simply type the artist name and then song name


**You: Maroon 5 - she will be loved ✅**



**You: she will be loved - Maroon 5 ❌    -> folder output -> Folder output: Artist[She will be loved] -> Song: Maroon 5**



**You: She will be loved❓ -> folder output -> Folder output: Artist[if song is well known Maroon 5] -> Song: [if song is well known she will be loved]**

It is generally recommended to put in the artist name and song name for singers
who are not well known 

as youtube may sometimes get the wrong video title for them. 


## How to download a specific audio remix/cover from a specific channel?


You: Channel name Video title

(please note doing this will generally generate the wrong artist name and cover, as these artists are not well known as of yet.)



# FAQ:

**Why is the download soo slow? **



Generally speaking the YT-DLP module downloads audio relatively slow if you have a low internet speed or low spec computer



**Can I make improvements to the code and send it to you for an update?**



Of course!
contact me here -> pereira.luis1@outlook.com with the title of **YouTube Bot Repo**


** I did everything but it's not moving the music to my server! **

Make sure your container has the same path as your openmediavault folder
![image](https://user-images.githubusercontent.com/92952654/221710579-666e285c-691a-42a5-8acb-fcb0df6b9ec1.png)




**How can I support you?**


[You can by buying me a coffee here...](https://www.buymeacoffee.com/LuisPereira) :) thank you!





