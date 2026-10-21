# Authorization scopes

`AuthorizationScope` is split into multiple subclasses that reflect the [Spotify scope documentation](https://developer.spotify.com/documentation/web-api/concepts/scopes). This page lists the methods associated with each scope group. For method parameters and return types, see the [API reference](https://pub.dev/documentation/spotify/latest/spotify/spotify-library.html).

The library methods `save`, `remove`, and `contains` receive a list of typed Spotify URI objects (`saveOne`, `removeOne`, and `containsOne` receive a single object, respectively). Each URI object takes a Spotify ID, for example `TrackUri('trackId')`.

### `AuthorizationScope.user`

```dart
spotify.search.get()
spotify.me.get()
```

### `AuthorizationScope.playlist`

```dart
spotify.me.playlists.saved()
spotify.me.playlists.create()
spotify.playlists.addTrack()
spotify.playlists.addTracks()
spotify.playlists.updatePlaylist()
spotify.playlists.removeTrack()
spotify.playlists.removeTracks()
spotify.playlists.replace()
spotify.playlists.clear()
spotify.playlists.reorder()
spotify.playlists.updatePlaylistImage()

// With PlaylistUri
spotify.me.library.contains()
spotify.me.library.containsOne()
spotify.me.library.save()
spotify.me.library.saveOne()
spotify.me.library.remove()
spotify.me.library.removeOne()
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
spotify.player.startWithTracks()
spotify.player.startWithContext()
spotify.player.resume()
spotify.player.addToQueue()
spotify.player.currentlyPlaying()
spotify.player.queue()
spotify.player.transfer()
```

### `AuthorizationScope.library`

```dart
spotify.me.albums.saved()
spotify.me.tracks.saved()
spotify.me.episodes.saved()
spotify.me.audiobooks.saved()
spotify.me.shows.saved()

// With AlbumUri, TrackUri, EpisodeUri, AudiobookUri, or ShowUri
spotify.me.library.contains()
spotify.me.library.containsOne()
spotify.me.library.save()
spotify.me.library.saveOne()
spotify.me.library.remove()
spotify.me.library.removeOne()
```

### `AuthorizationScope.listen`

```dart
spotify.episodes.get()
spotify.shows.get()
spotify.shows.episodes()
spotify.chapters.get()
spotify.audiobooks.chapters()
spotify.me.topTracks()
spotify.me.topArtists()
spotify.me.recentlyPlayed()
```

### `AuthorizationScope.follow`

```dart
spotify.me.following()

// With ArtistUri or UserUri
spotify.me.library.contains()
spotify.me.library.containsOne()
spotify.me.library.save()
spotify.me.library.saveOne()
spotify.me.library.remove()
spotify.me.library.removeOne()
```
