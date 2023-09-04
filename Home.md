[WIP]
# Pre-Requisites
Before you start, you need a couple of things

- [Plex Server](#Getting-Your-Server): URL to your plex server
- [Plex Token](#Getting-Your-Plex-Token): Plex token to allow communication to your plex server
- [Library Section Directory path](#Getting-your-Library-Section-Directory-Path): path to your folder where your music and playlists are located
- [Playlists are prepped for upload](#Setting-up-your-Playlists):
    - Tracks inside your playlist need to be inside your plex Library Section Directory
    - Playlist files should be inside your Library Section Directory

## Getting Your Server
Your Server URL is going to be the IP address of where you are hosting your Plex Media Server (PMS) and the port exposed, typically 32400 is the default. It should look something like this:
`http://192.168.XX.XX:32400`


## Getting Your Plex Token
[See Here for plex article](https://support.plex.tv/articles/204059436-finding-an-authentication-token-x-plex-token/)
1. In your library, go to any track and click on the three dots and select `Get Info`

![Screenshot from 2023-08-27 16-56-08](https://github.com/rchr157/plex-playlists/assets/31231317/e2611025-3f20-42b1-a8eb-4b7e492230fc)

2. Click on the `View XML` at the bottom left corner of the window

![Screenshot from 2023-08-27 16-58-51](https://github.com/rchr157/plex-playlists/assets/31231317/36a5c4ef-349d-4793-ad01-488c350a5f53)

3. A new page pops up with the xml data for the item. Your Plex Token is located at the end of the url for that page. Copy the characters after `X-Plex-Token=`.

![image](https://github.com/rchr157/plex-playlists/assets/31231317/90103830-16cc-4ac3-a4da-d41f2167f4f8)

## Getting your Library Section Directory Path
1. On your plex server go to your library settings by clicking on the three dots next to your library name, then click on `Manage Library` and `Edit`.

![Screenshot from 2023-08-27 17-13-51](https://github.com/rchr157/plex-playlists/assets/31231317/2a42e2b7-e5ff-4212-a7a0-5c31932bb820)

2. This brings up your settings for that specific library. Click on the `Add Folder` on the side and it will show you the folders your Library section can view

![Screenshot from 2023-08-29 13-35-01](https://github.com/rchr157/plex-playlists/assets/31231317/78f81ff9-8503-4531-b28b-dcd1a5396865)

This is your Library Section Directory Path. You can add more than one directory for your library section, but it is easier to have a single directory per library section. 


## Setting up your Playlists
In order to make sure your playlists are loaded properly you need to make sure of two things:
- Tracks inside your playlist files use the same path as your desired [Library Section Directory](#Getting-your-Library-Section-Directory-Path). The [Playlist Tab](#Converting-Path-in-Playlist-files) can help with that. Example:

![Screenshot from 2023-08-23 17-00-22](https://github.com/rchr157/plex-playlists/assets/31231317/33cd4a60-719c-4672-82e7-7a216e4c3208)


- The playlist files need to be inside your Library Section Directory.Example:

The library section for my main music collection is located in `/data/music/main`, I made a folder for my playlists named `__Playlists` that sits along all my artist folders.
```
├── /data/music/main
│   ├── __Playlists
│   │   ├── 1-Test.m3u
│   │   ├── Playlist2.m3u
│   │   ├── Playlist3.m3u
│   ├── Artist1
│   │   ├── Album1
│   │   │   ├── 01 - track1.mp3
│   │   │   ├── 02 - track2.mp3
│   │   │   ├── 03 - track3.mp3
...

```

# Uploading a Playlist

Make sure you've met the pre-requisites already.
- If you need to change the path to the tracks you can do that in the [Playlist Tab](#Converting-Path-in-Playlist-files)

1. Go to the Plex Tab
4. Connect to your plex by clicking the `Connect` button. 
5. Select which Library Section you want to upload to.
7. Click the `Upload` button and select which playlists you want to upload.

If you run into issues, take a look at the [Troubleshooting section](#Troubleshooting-Tips)


# Downloading a Playlist
Make sure you've met the pre-requisites already.
1. Go to the Settings Tab.
2. Enter an export path where you want your downloaded playlists to be saved.
3. Go to the Plex Tab.
4. Connect to your plex by clicking the `Connect` button. 
5. Select which Library Section you want to upload to.
6. Select the Directory path your Library Section uses.
    - If you need to add a new path, go to the settings path and add a new Library Section Directory Path
7. Select a single or multiple playlists to download.


# Converting Path in Playlist files
1. Go to Settings Tab.
2. Enter Export path where you want your converted playlists to be saved at.
3. Go to the Playlist Tab.
4. Select what the correct path should be.
    - This should match the Library Section Directory you will be uploading to. [See here](#Getting-your-Library-Section-Directory-Path)
5. Click on `Convert` button.
6. Select playlists to convert.


# Troubleshooting Tips:
Sometimes things don't work out the way we expect them. If you are encountering issues, check the following:
- If you don't have existing playlists in your library section, you may need to create a playlist on the plex server first then try uploading.
- The path you are telling plex to look for your playlist is not correct:
    - Double check your playlists are located inside the directory of the library section you are trying to upload.
    - Double check the path you in your playlists match the directory of the library section you are trying to upload.
- Double check the path inside your playlist to the tracks, it should start with the same path as the folder for your library section.
- Make sure the playlists are in the folder you are telling plex they are located at.
- Try restarting your server then try uploading again.
