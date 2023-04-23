The `AuthorizationScopes` are split into multiple subclasses. They reflect the [spotify scope documentation](https://developer.spotify.com/documentation/web-api/concepts/scopes). This wiki lists all the methods, which are involved in the `AuthorizationScope`. For more detailed documentation, check out the [api reference](https://pub.dev/documentation/spotify/latest/spotify/spotify-library.html).

### `AuthorizationScope.user`

```dart
spotify.search.get()
spotify.me.get()
```

### `AuthorizationScope.playlist`

```dart
spotify.playlists.followedBy()
spotify.playlists.me()
spotify.users.playlist()
spotify.playlists.followPlaylist()
spotify.playlists.unfollowPlaylist()
spotify.playlists.addTrack()
spotify.playlists.addTracks()
spotify.playlists.createPlaylist()
spotify.playlists.updatePlaylist()
spotify.playlists.removePlaylist()
spotify.playlists.createPlaylist()
spotify.playlists.removeTrack()
spotify.playlists.removeTracks()
spotify.playlists.replace()
spotify.playlists.reorder()
spotify.playlists.updatePlaylistImage()
```
### `AuthorizationScope.images`

```dart
spotify.playlists.updatePlaylistImage()
```
### `AuthorizationScope.connect`

```dart
spotify.player.devices()
spotify.player.playbackState()
spotify.player.pause()
spotify.player.previous()
spotify.player.next()
spotify.player.seek()
spotify.player.volume()
spotify.player.shuffle()
spotify.player.repeat()
spotify.player.startOrResume()
spotify.player.addToQueue()
spotify.player.currentlyPlaying()
spotify.player.queue()
spotify.player.transfer()
```
### `AuthorizationScope.library`

```dart
spotify.me.savedEpisodes()
spotify.me.containsSavedEpisodes()
spotify.me.savedAlbums()
spotify.me.containsSavedAlbums()
spotify.tracksMe.contains()
spotify.tracksMe.containsOne()
spotify.tracksMe.saved()
spotify.me.removeAlbums()
spotify.me.removeEpisodes()
spotify.me.saveEpisodes()
spotify.me.saveAlbums()
spotify.tracksMe.saveOne()
spotify.tracksMe.save()
spotify.tracksMe.remove()
spotify.tracksMe.removeOne()
```
### `AuthorizationScope.listen`

```dart
spotify.episodes.get()
spotify.episodes.list()
spotify.shows.get()
spotify.shows..list()
spotify.shows.episodes()
spotify.me.topTracks()
spotify.me.topArtists()
spotify.player.currentlyPlaying()
```
### `AuthorizationScope.follow`

```dart
spotify.me.isFollowing()
spotify.me.following()
spotify.me.follow()
spotify.me.unfollow()
```
