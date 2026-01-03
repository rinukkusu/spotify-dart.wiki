The categories reflect the [spotify reference index](https://developer.spotify.com/documentation/web-api/reference/#reference-index). All listed endpoints that are checked are implemented.

**Note, that the deprecated endpoints might not work in the future, as they will be shut down by spotify.**

<details>

<summary>Albums (fully supported)</summary>

* [x] [Get Album](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-an-album)
* [x] [Get multiple Albums](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-multiple-albums)
* [x] [Get Tracks of an Album](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-an-albums-tracks)
* [x] [Get User's Saved Albums](https://developer.spotify.com/documentation/web-api/reference/#/operations/get-users-saved-albums)
* [x] [Save Albums for Current User](https://developer.spotify.com/documentation/web-api/reference/#/operations/save-albums-user)
* [x] [Remove Albums for Current User](https://developer.spotify.com/documentation/web-api/reference/#/operations/remove-albums-user)
* [x] [Check User's Saved Albums](https://developer.spotify.com/documentation/web-api/reference/#/operations/check-users-saved-albums)
* [x] [Get new releases](https://developer.spotify.com/documentation/web-api/reference/#/operations/get-new-releases)

</details>

<details>
<summary>Artists (fully supported)</summary>

* [x] [Get an Artist](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-an-artist)
* [x] [Get Artists Top Tracks](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-an-artists-top-tracks)
* [x] [Get Related Artists (deprecated by spotify)](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-an-artists-related-artists)
* [x] [Get muliple Artists](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-multiple-artists)
* [x] [Get related Artists of an Artist](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-an-artists-related-artists)
* [x] [Get an Artist's Album](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-an-artists-albums)

</details>

<details open>

<summary>Audiobooks</summary>

* [ ] Get an audiobook
* [ ] Get several audiobooks
* [ ] Get audiobook chapters
* [ ] Get user's saved audiobooks
* [ ] Save Audiobooks for Current User
* [ ] Remove User's Saved Audiobooks
* [ ] Check User's Saved Audiobooks 

</details>

<details>
<summary>Categories (fully supported)</summary>

* [x] [Get several browse categories](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-categories)
* [x] [Get a category](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-a-category)
* [x] [Get Recommendation (deprecated by spotify)](https://developer.spotify.com/documentation/web-api/reference/#/operations/get-recommendations)

</details>

<details open>

<summary>Chapters</summary>

* [ ] Get a Chapter
* [ ] Get several Chapters

</details>

<details>

<summary>Episodes (fully supported)</summary>

* [x] Get multiple episodes
* [x] Get an Episode
* [x] Save Episodes for User
* [x] Remove User's Saved Episodes
* [x] Check User's Saved Episodes

</details>

<details>
<summary>Users (fully supported)</summary>

* [x] [Follow Artist](https://developer.spotify.com/documentation/web-api/reference/#endpoint-follow-artists-users)
* [x] [Follow Playlist](https://developer.spotify.com/documentation/web-api/reference/#endpoint-follow-playlist)
* [x] [Unfollow Playlist](https://developer.spotify.com/documentation/web-api/reference/#endpoint-unfollow-playlist)
* [x] [Check if Users Follow a Playlist](https://developer.spotify.com/documentation/web-api/reference/#/operations/check-if-user-follows-playlist)
* [x] [Check if Users Follow Artist or Users](https://developer.spotify.com/documentation/web-api/reference/#/operations/check-current-user-follows)
* [x] [Get User's Followed Artists](https://developer.spotify.com/documentation/web-api/reference/#/operations/get-followed)
* [x] [Follow Artists or Users](https://developer.spotify.com/documentation/web-api/reference/#/operations/follow-artists-users)
* [x] [Unfollow Artists or Users](https://developer.spotify.com/documentation/web-api/reference/#/operations/unfollow-artists-users)
* [x] [Check If User Follows Artists or Users](https://developer.spotify.com/documentation/web-api/reference/#/operations/check-current-user-follows)
* [x] [Get a User's Top Items](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-users-top-artists-and-tracks)
* [x] [Get Current User's Profile](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-current-users-profile)
* [x] [Get a User's Profile](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-users-profile)

</details>

<details>

<summary>Tracks (fully supported)</summary>

* [x] [Get a Track](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-track)
* [x] [Get Audio Features for Several Tracks (deprecated by spotify)](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-several-audio-features)
* [x] [Get Audio Features for a Track (deprecated by spotify)](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-audio-features)
* [x] Get Audio Analysis for a Track (deprecated by spotify)
* [x] [Get User's Saved Tracks](https://developer.spotify.com/documentation/web-api/reference/#/operations/get-users-saved-tracks)
* [x] [Save Tracks for User](https://developer.spotify.com/documentation/web-api/reference/#/operations/save-tracks-user)
* [x] [Remove User's Saved Tracks](https://developer.spotify.com/documentation/web-api/reference/#/operations/remove-tracks-user)
* [x] [Check User's Saved Tracks](https://developer.spotify.com/documentation/web-api/reference/#/operations/check-users-saved-tracks)
* [x] [Get User's Saved Episodes](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-users-saved-shows)
* [x] [Get Several Tracks](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-several-tracks)
* [x] Get recommended tracks (deprecated by spotify)

</details>

<details>
<summary>Markets (fully supported)</summary>

* [x] Get Available Markets

</details>

<details>
<summary>Player (fully supported)</summary>

* [x] Get Information About The User's Current Playback
* [x] Transfer a User's Playback
* [x] [Get a User's Available Devices](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-a-users-available-devices)
* [x] [Get the User's Currently Playing Track](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-the-users-currently-playing-track)
* [x] Start/Resume a User's Playback
* [x] Pause a User's Playback
* [x] Skip User’s Playback To Next Track
* [x] Skip User’s Playback To Previous Track
* [x] Seek To Position In Currently Playing Track
* [x] Set Repeat Mode On User’s Playback
* [x] Set Volume For User's Playback
* [x] [Toggle Shuffle For User’s Playback](https://developer.spotify.com/documentation/web-api/reference/#/operations/toggle-shuffle-for-users-playback)
* [x] [Get Current User's Recently Played Tracks](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-recently-played)
* [x] [Add an item to queue](https://developer.spotify.com/documentation/web-api/reference/#/operations/add-to-queue)

</details>

<details><summary>Playlists (fully supported)</summary>


* [x] [Get a List of Current User's Playlists](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-a-list-of-current-users-playlists)
* [x] [Get a List of a User's Playlists](https://developer.spotify.com/documentation/web-api/reference/#/operations/get-list-users-playlists)
* [x] [Create a Playlist](https://developer.spotify.com/documentation/web-api/reference/#/operations/create-playlist)
* [x] [Get a Playlist](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-playlist)
* [x] Change a Playlist's Details
* [x] [Get a Playlist's Items](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-playlists-tracks)
* [x] [Add Items to a Playlist](https://developer.spotify.com/documentation/web-api/reference/#endpoint-add-tracks-to-playlist)
* [x] Reorder or Replace a Playlist's Items
* [x] [Remove Items from a Playlist](https://developer.spotify.com/documentation/web-api/reference/#endpoint-remove-tracks-playlist)
* [x] Get a Playlist Cover Image
* [x] Upload a Custom Playlist Cover Image
* [x] Get all featured playlists (deprecated by spotify)
* [x] Get a category's playlists (deprecated by spotify)

</details>

<details><summary>Search (fully supported)</summary>

* [x] [Search for an item](https://developer.spotify.com/documentation/web-api/reference/#endpoint-search)

</details>
<details><summary>Shows (fully supported)</summary>

* [x] [Get Multiple Shows](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-multiple-shows)
* [x] [Get a Show](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-a-show)
* [x] [Get Show's Episodes](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-a-shows-episodes)
* [x] [Get User's Saved Shows](https://developer.spotify.com/documentation/web-api/reference/#/operations/get-users-saved-shows)
* [x] [Save Shows for Current User](https://developer.spotify.com/documentation/web-api/reference/#/operations/save-shows-user)
* [x] [Remove User's Saved Shows](https://developer.spotify.com/documentation/web-api/reference/#/operations/remove-shows-user)
* [x] [Check User's Saved Shows](https://developer.spotify.com/documentation/web-api/reference/#/operations/check-users-saved-shows)

</details>