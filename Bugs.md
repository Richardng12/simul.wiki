List of current bugs:

Due to our usage of the beta Spotify Web Player SDK, there were many issues with playback that were unavoidable.

List of current bugs that will be fixed in the future

* Music does not stop playing when leaving lobby, only when refreshing
* If the user joins a lobby with a song already playing and the first song been passed, the second user cannot play the song and the loading bar will be too large.
* When two users are in the same lobby, and one of them queue a song, it will be synced, however if another song is queued, both users may have to refresh the page. To remedy this, queue all the songs you want first, then get all users to refresh the page. This is problem between socket.io and the Spotify SDK sending messages to eachother
* Lyric sometimes fails. This is due to some artists and song names not being able to convert to the desired inputs correctly.
