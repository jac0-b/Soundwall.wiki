#### For AlbumPaper to know what song you're playing it needs to connect to the appropriate API using your API keys. This page will guide you through the process of obtaining these keys for Spotify and Last.fm. Spotify is recommended as the album art quality is often better but Last.fm is a little easier to setup.

# Spotify
#### 1. Head over to the [Spotify developer dashboard](https://developer.spotify.com/dashboard/login) and create a non-commercial app, call it whatever you like, select any use case and give it a description.

<img src = https://github.com/jac0b-w/AlbumPaper/blob/master/readme_images/image1.png width=400>

#### 2. Once you are on the app page go to EDIT SETTINGS > Redirect URIs, enter ``` http://localhost:8080/ ``` __exactly__ and make sure to save it.

<img src = https://github.com/jac0b-w/AlbumPaper/blob/master/readme_images/image2.png width=600>

#### 3. Spotify now creates your App in _Development mode_ which means you need to add the email of the account you want to use. Go to USERS AND ACCESS > ADD NEW USER and enter your name and email. Wait a few seconds for it to pop up in the list.

#### 4. Press BACK TO DASHBOARD and then SHOW CLIENT SECRET. Copy and paste the Client ID and Client Secret from developer.spotify.com into the AlbumPaper settings and press Save.

<img src = https://github.com/jac0b-w/AlbumPaper/blob/master/readme_images/image3.png width=700>

#### 5. Your browser should open to the account.spotify.com Authorization page and press _Save_.

#### 6. Sign into your account and press **AGREE**

#### 7. You will be redirected to `http://localhost:8080/`. An _Authorisation Successful_ page should appear.
**[Troubleshooting] Some users have not been shown the _Authorisation Successful_ page and have found _This site can’t be reached_ instead. Try quitting the app and opening it again and failing that restart your system. If you still experience issues after a restart please create an issue.**

# Last.fm

#### 1. Create a new API account [here](https://www.last.fm/api/account/create) enter an email and an application name a callback URI is __not__ required.

<img src = https://github.com/jac0b-w/AlbumPaper/blob/master/readme_images/image4.png width=500>

#### 2. Press **Submit** and add the API Key to the AlbumPaper settings you do __not__ need the shared secret key.

#### 3. Add your last.fm username to the AlbumPaper settings and press _Save_.