For AlbumPaper to know what song you're playing it needs to connect to the appropriate API using your API keys. This will guide you how to get these keys for Spotify and Last.fm

# Spotify
1. Head over to the [Spotify developer dashboard](https://developer.spotify.com/dashboard/login) and create a non-commercial app, call it whatever you like, select any use case and give it a description.

<img src = https://github.com/jac0b-w/AlbumPaper/blob/master/readme_images/image1.png width=300>

2. Once you are on the app page go to EDIT SETTINGS > Redirect URIs, enter ``` http://localhost:8080/ ``` __exactly__ and make sure to save it.

<img src = https://github.com/jac0b-w/AlbumPaper/blob/master/readme_images/image2.png width=300>

3. Copy and paste the Client ID and Client Secret from developer.spotify.com into the AlbumPaper settings and press save

<img src = https://github.com/jac0b-w/AlbumPaper/blob/master/readme_images/image3.png width=700>

4. Your browser should open to account.spotify.com

5. Sign into your account and press **AGREE**

6. You will be redirected to `http://localhost:8080/`. An _Authorisation Successful_ page should appear.

**[Notice] Some users have not been shown the _Authorisation Successful_ page and have found _This site can’t be reached_ instead. It is likely that the authorisation did work without a success page and after a restart the program will work. Optionally you can check the directory of the app (Program Files (x86) by default) to check a `.cache` file was created.** If you still experience issues after a restart please create an issue.

# Last.fm

1. Create a new API account [here](https://www.last.fm/api/account/create) enter an email and an application name a callback URI is __not__ required.

<img src = https://github.com/jac0b-w/AlbumPaper/blob/master/readme_images/image4.png width=500>

2. Press **Submit** and add the API Key to the AlbumPaper settings you do __not__ need the shared secret key.

3. Add your last.fm username to the AlbumPaper settings.