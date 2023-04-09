Welcome to the spotify-dart wiki!

## Implemented Endpoints

The categories reflect the [spotify reference index](https://developer.spotify.com/documentation/web-api/reference/#reference-index). All listed endpoints that are checked are implemented.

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
* [x] [Get Related Artists](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-an-artists-related-artists)
* [x] [Get muliple Artists](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-multiple-artists)
* [x] [Get related Artists of an Artist](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-an-artists-related-artists)
* [x] [Get an Artist's Album](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-an-artists-albums)

</details>

<details>
<summary>Categories (fully supported)</summary>

* [x] [Get several browse categories](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-categories)
* [x] [Get a category](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-a-category)
* [x] [Get Recommendation](https://developer.spotify.com/documentation/web-api/reference/#/operations/get-recommendations)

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

<summary>Tracks</summary>

* [x] [Get a Track](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-track)
* [x] [Get Audio Features for Several Tracks](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-several-audio-features)
* [x] [Get Audio Features for a Track](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-audio-features)
* [ ] Get Audio Analysis for a Track
* [x] [Get User's Saved Tracks](https://developer.spotify.com/documentation/web-api/reference/#/operations/get-users-saved-tracks)
* [x] [Save Tracks for User](https://developer.spotify.com/documentation/web-api/reference/#/operations/save-tracks-user)
* [x] [Remove User's Saved Tracks](https://developer.spotify.com/documentation/web-api/reference/#/operations/remove-tracks-user)
* [x] [Check User's Saved Tracks](https://developer.spotify.com/documentation/web-api/reference/#/operations/check-users-saved-tracks)
* [x] [Get User's Saved Episodes](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-users-saved-shows)
* [x] [Get Several Tracks](https://developer.spotify.com/documentation/web-api/reference/#endpoint-get-several-tracks)
* [ ] Get recommended tracks

</details>

<details><summary>Markets</summary>

* [ ] Get Available Markets

</details>

<details><summary>Player</summary>

* [x] Get Information About The User's Current Playback
* [ ] Transfer a User's Playback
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
* [x] Get all featured playlists
* [x] Get a category's playlists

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


## Authorization
#### Client Credentials Flow
This flow is recommended when you only need access to public Spotify data. It cannot be used to access or manage a user's private data.

```dart
final credentials = SpotifyApiCredentials(clientId, clientSecret);
final spotify = SpotifyApi(credentials);
```
See the [wiki](https://github.com/rinukkusu/spotify-dart/wiki) for a list of implemented API endpoints.

#### Authorization Code Flow
This flow is suitable for long-running applications when you need to access or manage a user's private data. The Authorization Code Flow is a complex process, so it's highly recommended to read through [Spotify's Authorization Guide][spotify_auth] before attempting. Note that this package simplifies the creation of the authorization URI and the process of requesting tokens after receiving an authorization code.

```dart
final credentials = SpotifyApiCredentials(clientId, clientSecret);
final grant = SpotifyApi.authorizationCodeGrant(credentials);

// The URI to redirect to after the user grants or denies permission. It must
// be in your Spotify application's Redirect URI whitelist. This URI can
// either be a web address pointing to an authorization server or a fabricated
// URI that allows the client device to function as an authorization server.
final redirectUri = 'https://example.com/auth';

// See https://developer.spotify.com/documentation/general/guides/scopes/
// for a complete list of these Spotify authorization permissions. If no
// scopes are specified, only public Spotify information will be available.
final scopes = [AuthorizationScope.user.readEmail, AuthorizationScope.library.read];

final authUri = grant.getAuthorizationUrl(
  Uri.parse(redirectUri),
  scopes: scopes, // scopes are optional
);

// `redirect` is an imaginary function that redirects the resource owner's
// browser to the `authUri` on the authorization server. Once the resource
// owner has authorized, they'll be redirected to the `redirectUri` with an
// authorization code. The exact implementation varies across platforms.
await redirect(authUri);

// `listen` is another imaginary function that listens for a request to
// `redirectUri` after the user grants or denies permission. Again, the
// exact implementation varies across platforms.
final responseUri = await listen(redirectUri);

final spotify = SpotifyApi.fromAuthCodeGrant(grant, responseUri);
```

<details>
  <summary>Click here to learn how to implement the imaginary functions mentioned above.</summary>
  
  -----
  
  Unfortunately, there's not a universal example for implementing the imaginary functions, `redirect` and `listen`, because different options exist for each platform.
      
  For Flutter apps, there's two popular approaches:
  1. Launch a browser using [url_launcher][] and listen for a redirect using [uni_links][].
      ```dart
      if (await canLaunch(authUri)) {
        await launch(authUri);
      }

      ...
  
      final linksStream = getLinksStream().listen((String link) async {
        if (link.startsWith(redirectUri)) {
          responseUri = link;
        }
      });
      ```

  2. Launch a WebView inside the app and listen for a redirect using [webview_flutter][].
      ```dart
      WebView(
        javascriptMode: JavascriptMode.unrestricted,
        initialUrl: authUri,
        navigationDelegate: (navReq) {
          if (navReq.url.startsWith(redirectUri)) {
            responseUri = navReq.url;
            return NavigationDecision.prevent;
          }
          
          return NavigationDecision.navigate;
        },
        ...
      );
      ```
   
  For Dart apps, the best approach depends on the available options for accessing a browser. In general, you'll need to launch the authorization URI through the client's browser and listen for the redirect URI.
</details>

#### Refreshing Using Serverside Code Flow
When using the Authorization Code Flow where the client requests a code and is exchanged on the server for the access token and refresh token, a custom client needs to be instantiated to handle the refreshing (as there is no client secret present within the application).

In this flow, you will have to manually save the user's access token and refresh token somewhere (secure storage on device or serverside).

```dart
import 'package:oauth2/oauth2.dart' as oauth2;

// starting with an accesstoken and/or refresh token
var credentials = new oauth2.Credentials(YOUR_ACCESS_TOKEN, 
    refreshToken: YOUR_REFRESH_TOKEN,
    tokenEndpoint: Uri.parse('https://accounts.spotify.com/api/token')
);

var client = new oauth2.Client(credentials,
    identifier: YOUR_SPOTIFY_CLIENT_ID,
);

var spotify = new SpotifyApi.fromClient(client);
```

Where you replace:
  * `YOUR_ACCESS_TOKEN`: The User's saved access token (even if expired)
  * `YOUR_REFRESH_TOKEN`: Cached refresh token 
  * `YOUR_SPOTIFY_CLIENT_ID`: The client identifier of your application

#### Saved Credentials Flow
No one wants to redo the Authorization Code Flow for every login or app start. If you save your credentials somewhere while authenticated, you can reconnect to Spotify later by passing those credentials into the constructor. If the access token is expired at this point, the credentials will be automatically refreshed. If the refresh token has been revoked for any reason, an exception will be thrown and you'll need to reauthenticate through another flow.

```dart
// Connect to Spotify using the Authorization Code Flow
final spotify = SpotifyApi(...);

// Save the credentials somewhere (local storage, database etc.)
someService.saveCredentials(spotify.getCredentials());

...

// Retrieve the saved credentials and use them to connect to Spotify
final credentials = someService.retrieveCredentials();

// All of these fields are required for the Saved Credentials Flow
final spotifyCredentials = SpotifyApiCredentials(
    credentials.clientId,
    credentials.clientSecret,
    accessToken: credentials.accessToken,
    refreshToken: credentials.refreshToken,
    scopes: credentials.scopes,
    expiration: credentials.expiration,
  );

final spotify = SpotifyApi(spotifyCredentials);

//The refresh token can be used to obtain just one access token. After token retrieval, a new refresh token is provided.
someService.saveCredentials(spotify.getCredentials());
```

If, for any reason, you are planning to leave the app open in the background for a very long time and access Spotify's API with variable intervals, spotify-dart will automatically refresh the token if it's expired and updates you with the new credentials (in particular you need the new refresh token) by using the following methods.

```dart
SpotifyApi api = SpotifyApi(spotifyCredentials, onCredentialsRefreshed: (SpotifyApiCredentials newCred) async {
          await _saveCredentials(newCred);
          print("Saved from oauth" + newCred.refreshToken);
        });
``` 

#### Access Token authentication
In case you already have a valid access token and you don't need to complete any of the above flows you can use this constructor.

```dart
var spotify = SpotifyApi.withAccessToken(accessToken);
```

In that case, you are responsible of refreshing and updating the token accordingly.