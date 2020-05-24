## Spotify API
https://developer.spotify.com/documentation/web-api/reference/  
We used the end points from the Spotify API to get particular song information such as album cover, song name, song time etc.

## Spotify Webplayer SDK
https://developer.spotify.com/documentation/web-playback-sdk/  

The web player SDK was used in order to play the song in the web application. The difficulty of this is that it is primarily JavaScript based and requires to be important via a ``<script>`` tag. To overcome this issue, the [react-load-script](https://www.npmjs.com/package/react-load-script) library was used in order to load the web player during run time.