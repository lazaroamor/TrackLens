# TrackLens

TrackLens is an Android app where the community discovers, builds and verifies the tracklists of DJ sets.

Anyone with an account can add a DJ set, list the tracks played with their timestamps, and confirm tracks added by others. A track becomes verified once enough users confirm it. The goal is a reliable, community-curated tracklist for every set.

> **Status:** in development, not yet published. A closed test on Google Play is planned.

## Features

- Browse popular and recent DJ sets
- Search sets, artists, tracks and users
- Create a set from a YouTube link or by hand, with duplicate detection
- Add tracks with timestamps; confirm or report tracks added by others
- Artist and track pages with the sets where each track appears
- Community-proposed BPM and musical key (Camelot) for each track
- Favourites and user profiles

## Screenshots

<p>
  <img src="screenshots/explore.png" width="22%" alt="Home">
  <img src="screenshots/session_detail.png" width="22%" alt="Session detail">
  <img src="screenshots/track.png" width="22%" alt="Track page">
  <img src="screenshots/artist.png" width="22%" alt="Artist page">
  <img src="screenshots/create_session.png" width="22%" alt="Create Session page">
</p>

## Music metadata

TrackLens uses the Deezer API only to identify the tracks and artists that users submit, so they can be shown with their official name, cover and artist picture, and linked back to Deezer ("open in Deezer"). Images are loaded from Deezer's CDN and are never re-hosted. The app does not use audio previews or any streaming content.

## Tech

Kotlin · Jetpack Compose · MVVM + Clean Architecture · Hilt · Firebase (Auth, Firestore, Cloud Functions) · Algolia · Retrofit · Coil

## Contact

Lázaro Amor Cánovas — lazaroamor99@gmail.com
