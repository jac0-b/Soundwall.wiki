For AlbumPaper to know what song you're playing it needs to connect to the appropriate API using your API keys. This page will guide you through the process of obtaining these keys for Spotify and Last.fm. Spotify is recommended as the album art quality is often better but Last.fm is a little easier to setup.

# Spotify
### Spotify now requires a premium account to create API keys. If you have a free account use Last.fm instead.
<img src = https://github.com/user-attachments/assets/863527ea-83ca-4f8b-ad93-6b539089ec02 width=700>



1. Head over to the [Spotify developer dashboard](https://developer.spotify.com/dashboard/login) and press _Create app_. Call it whatever you like and add a description.

2. In _Redirect URIs_ enter ``` http://127.0.0.1:8080/ ``` *__exactly__* and press _Add_.

3. Select _Web API_ for "Which API/SDKs are you planning to use?"

4. Agree to the "Spotify Developer Terms of Service" and press _Save_.

<img src = https://github.com/user-attachments/assets/a337fccf-8fe5-431e-bc93-15e5813081db width=700>

5. Copy the the Client ID and paste it into Soundwall. Press _View client secret_ and copy the Client secret into Soundwall.

6. Press _Save_ in Soundwall. This should open a browser window which may ask you to sign in. Press _Agree_ to allow Soundwall to see your currently playing track. Soundwall should now be setup. Play some music.

[Notice] If this step fails try quitting Soundwall and starting it again.

# Last.fm

1. Create a new API account [here](https://www.last.fm/api/account/create) enter an email and an application name a callback URI is __not__ required.

<img src = https://github.com/jac0-b/Soundwall/blob/master/readme_images/image4.png width=700>

2. Press _**Submit**_ and add the API Key to the Soundwall settings you DO NOT need the shared secret key.

3. Add your Last.fm username to the Soundwall settings and press _Save_.