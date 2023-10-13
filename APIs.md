
## Getting Your Plex Server URL
Your Server URL is going to be the local IP address of where you are hosting your Plex Media Server (PMS) and the port exposed, typically 32400 is the default. It should look something like this:
`http://192.168.XX.XX:32400` or `http://10.XX.XX.XX:32400`


## Getting Your Plex Token
[See Here for plex article](https://support.plex.tv/articles/204059436-finding-an-authentication-token-x-plex-token/)
1. In your library, go to any track and click on the three dots and select `Get Info`

![Screenshot from 2023-08-27 16-56-08](https://github.com/rchr157/plex-playlists/assets/31231317/e2611025-3f20-42b1-a8eb-4b7e492230fc)

2. Click on the `View XML` at the bottom left corner of the window

![Screenshot from 2023-08-27 16-58-51](https://github.com/rchr157/plex-playlists/assets/31231317/36a5c4ef-349d-4793-ad01-488c350a5f53)

3. A new page pops up with the xml data for the item. Your Plex Token is located at the end of the url for that page. Copy the characters after `X-Plex-Token=`.

![image](https://github.com/rchr157/plex-playlists/assets/31231317/90103830-16cc-4ac3-a4da-d41f2167f4f8)


## Spotify
In order to use the Spotify API to manage your playlist, you need the access tokens associated with a Spotify app:
1. Spotify Client ID: 32 character key
2. Spotify Secret Key: 32 character key
3. Spotify Redirect URI: arbitrary url

To obtain these, go to the [Spotify developer website](https://developer.spotify.com/) create an account and [create an app](https://developer.spotify.com/documentation/web-api/concepts/apps).

The 'Redirect URI' is arbitrary, but make sure you copy whatever you used in Spotify to the Plex-Playlists app.
> The redirect_uri argument or SPOTIPY_REDIRECT_URI environment variable must match the redirect URI added to your application in your Dashboard. The redirect URI can be any valid URI (it does not need to be accessible) such as http://example.com, http://localhost or http://127.0.0.1:9090.


Once you have created an app: 
1. Go to your dashboard. 
2. Click on the app name you just created. 
3. Click on Settings.
4. Click on "View Client Secret".

It should show you the access token details for your app. See below example:

![image](https://github.com/rchr157/plex-playlists/assets/31231317/40d1b865-f365-4d8b-97a2-6855d89ff429)
