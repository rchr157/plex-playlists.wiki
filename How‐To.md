# Downloading Playlists as M3U
## From Plex
1. Connect to Plex. Once connected you should see the dropdown option show your different libraries.

![2023-10-13 11-54-51_Plex_connected](https://github.com/rchr157/plex-playlists/assets/31231317/f90f45dc-2f00-46db-b3b9-d7585978903b)

2. Select which library you want to operate in. The directory path for that library will be shown beneath the library section and will be used when exporting to an m3u file. If you want a different path to be used, you can go to the Playlist tab and use the `Convert` button to change the path.

![2023-10-13 11-55-12_Plex_Sectionselected](https://github.com/rchr157/plex-playlists/assets/31231317/b616a981-f0ce-4cbb-b79e-61b80e657351)

3. Select which playlists you want to download. You can select one or multiple playlist to download.

![2023-10-13 12-03-43_Plex_multiselectplaylist](https://github.com/rchr157/plex-playlists/assets/31231317/19395ba0-9ccb-4da3-bf6a-ba9e9c19a9d2)

4. Click on the `M3U` Button. If you haven't entered an export directory in the settings page a pop up dialog will ask you to select where you want to save your files. Note: The app will automatically create a `plex` folder inside the directory you choose.

## From Spotify
1. Connect to Spotify. Once connected, you should see all your playlists and recommended playlists from Spotify.

![2023-10-13 11-55-31_Spotify_connected](https://github.com/rchr157/plex-playlists/assets/31231317/ef9a7b37-aae6-4da1-9977-9cc8118b511f)

2. Select which playlists you want to download. You can select a single playlist or multiple. A default directory path will be shown at the top and will be used when exporting to an m3u file. If you want a different path to be used, you can go to the Playlist tab and use the `Convert` button to change the path. 

![2023-10-13 12-03-58_Spotify_multiselectplaylist](https://github.com/rchr157/plex-playlists/assets/31231317/9a4afbb4-dc6a-4232-ab73-43a3235f7301)


3. Click on the `M3U` Button. If you haven't entered an export directory in the settings page a pop up dialog will ask you to select where you want to save your files. Note: The app will automatically create a `spotify` folder inside the directory you choose.

# Uploading Playlist from M3U
## To Plex
1. Connect to Plex.

![2023-10-13 11-54-51_Plex_connected](https://github.com/rchr157/plex-playlists/assets/31231317/f90f45dc-2f00-46db-b3b9-d7585978903b)

2. Select which library section you want to upload to.

![2023-10-13 11-55-12_Plex_Sectionselected](https://github.com/rchr157/plex-playlists/assets/31231317/b616a981-f0ce-4cbb-b79e-61b80e657351)

3. Click on the `Upload` button. A dialog window will pop up and ask you to select files to upload. You can select a single or multiple files to upload at once. If you had already entered a playlist directory in the settings tab, that will be the starting directory in the dialog window.

For new playlists, the playlist view will automatically update to show the newly added playlist. For playlist with the same name, it will treat the uploaded file as the latest version and add new tracks missing on the service playlist and remove tracks missing in the upload file. 

## To Spotify
1. Connect to Spotify.

![2023-10-13 11-55-31_Spotify_connected](https://github.com/rchr157/plex-playlists/assets/31231317/ef9a7b37-aae6-4da1-9977-9cc8118b511f)

2. Click on `Upload` button. A dialog window will pop up and ask you to select files to upload. You can select a single or multiple files to upload at once. If you had already entered a playlist directory in the settings tab, that will be the starting directory in the dialog window.

For new playlists, the playlist view will automatically update to show the newly added playlist. For playlist with the same name, it will treat the uploaded file as the latest version and add new tracks missing on the service playlist and remove tracks missing in the upload file. 


# Transferring Playlist between Plex/Spotify
1. Connect to Plex/Spotify.

![2023-10-13 11-54-51_Plex_connected](https://github.com/rchr157/plex-playlists/assets/31231317/f90f45dc-2f00-46db-b3b9-d7585978903b)

2. Select which playlists you want to transfer.

![2023-10-13 12-03-43_Plex_multiselectplaylist](https://github.com/rchr157/plex-playlists/assets/31231317/19395ba0-9ccb-4da3-bf6a-ba9e9c19a9d2)

3. Click on the `Transfer` Button. It will treat the originating playlist as the latest version, for example if transferring from Spotify to Plex, the Spotify playlist will be the latest version. This means it will add missing tracks from the Plex playlist, and remove missing tracks from the Spotify playlist.



# Converting Path in Playlist files
1. Go to Settings Tab.
2. Enter Export path where you want your converted playlists to be saved at.
3. Go to the Playlist Tab.
4. Select what the correct path should be.
    - This should match the Plex Library Section Directory if you are uploading via POST. [See here](#Getting-your-Library-Section-Directory-Path)
5. Click on `Convert` button.
6. Select playlists to convert.

# Combine Playlists
If you have two versions of the same playlist and would like to combine and keep all tracks from both playlists, you can use the combine feature.
1. Click on `Combine` Button.
2. Select two files you want to combine


# Push playlist to Plex via URL POST [WIP]
There are two ways to import playlists into Plex. 
1. The first way is by using the api to create/edit playlists and search and add individual tracks. This method is not 100% accurate, I've run into issues where it will not find a track in a library because it is a duplicate from another library. 
2. The second way is to manually place the playlist file in the directory for the plex library and send a URL POST to let Plex know of the playlist. This is how most other plex playlist scripts do their imports. Follow the rest of the section to make sure you have everything ready.

## Setting up your Playlists
In order to make sure your playlists are loaded properly you need to make sure of two things:
- Tracks inside your playlist files use the same path as your desired [Library Section Directory](#Getting-your-Library-Section-Directory-Path). The [Playlist Tab](#Converting-Path-in-Playlist-files) can help with changing the file paths in your m3u files to the correct path. Example:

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
## Getting your Library Section Directory Path
You can get the directory path from the Plex tab after selecting a library section. The directory path will be shown underneath selected library section. 

## Pushing playlist via POST
Coming Soon.
1. On the Settings tab, set the default playlist directory to the location of your playlists in the plex library directory
2. On the Settings tab, check the `Enable upload via POST` checkbox under the Plex Settings
3. On the Plex Tab, click on the upload, and select the via POST option.



# Troubleshooting Tips:
Sometimes things don't work out the way we expect them. If you are encountering issues, check the following:
- If you don't have existing playlists in your library section, you may need to create a playlist on the Plex server first then try uploading.
- The path you are telling Plex to look for your playlist is not correct:
    - Double check your playlists are located inside the directory of the library section you are trying to upload.
    - Double check the path you in your playlists match the directory of the library section you are trying to upload.
- Double check the path inside your playlist to the tracks, it should start with the same path as the folder for your library section.
- Make sure the playlists are in the folder you are telling Plex they are located at.
- Try restarting your server then try uploading again.