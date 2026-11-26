# MoviesApp — Banque Misr Android Development

A Movie App using Kotlin Android Studio.

MoviesApp is a native Android application written in Kotlin and built in Android Studio. It lets a user register and log in, browse a catalogue of movies and actors served by a REST backend, watch movie trailers inside the app, and keep a list of favourite movies. The repository holds the app from the Banque Misr Android Development work, as its name records.

## Features

- **Splash screen** that leads to the login screen.
- **Login and registration** against the backend, with checks for empty fields, e-mail format and matching passwords.
- **Bottom navigation** with three tabs: Movies, Actors and Favorites.
- **Movies list** loaded from the API, showing poster, name, director, duration, production year, category and rating.
- **Movie detail screen** with description and an in-app YouTube trailer player.
- **Actors list and actor detail screen** with profile picture and the actor's movies; tapping a movie opens its detail screen.
- **Favorites**: add or remove a movie with the heart button; the list is kept in memory for the running session.

## Tech stack

| Area | Used in this project |
|---|---|
| Language | Kotlin |
| Platform | Android SDK: compileSdk 32, targetSdk 32, minSdk 21 |
| Build | Gradle (wrapper 7.3.3), ViewBinding, `kotlin-parcelize` |
| UI | AndroidX AppCompat, Material Components (BottomNavigationView), ConstraintLayout, RecyclerView, CardView, CircleImageView |
| Structure | Activities and Fragments split into `data` and `presentation` packages; Parcelable models passed between screens |
| Networking | Retrofit 2.9 with the Gson converter |
| Images | Picasso |
| Video | YouTube Android Player API (`app/libs/YouTubeAndroidPlayerApi.jar`) |

## Backend

The app reads all data from a REST service. The base URL and endpoints are set in `app/src/main/java/com/example/moviesapp/data/Network/Apis.kt`:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `Users/login` | log in with e-mail and password |
| POST | `Users/register` | create an account |
| GET | `Movies/getmovies` | list of movies |
| GET | `Actors/getactors` | list of actors with their movies |

Base URL: `https://our-movie-service.herokuapp.com/`. The backend itself is not part of this repository. When a request fails, the app shows the error as a toast message.

## Repository structure

```
.
├── app/
│   ├── build.gradle
│   ├── libs/YouTubeAndroidPlayerApi.jar
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/com/example/moviesapp/
│       │   │   ├── data/            Models (API responses), Network (Retrofit API), singlton (User, Favorites)
│       │   │   └── presentation/    ViewModels, ui/activity, ui/adapter, ui/fragment
│       │   └── res/                 layouts, drawables, bottom navigation menu, values
│       ├── test/                    unit test template
│       └── androidTest/             instrumented test template
├── build.gradle
├── settings.gradle
├── gradle.properties
├── gradle/
├── gradlew
└── gradlew.bat
```

## Build and run

1. Install Android Studio with an Android SDK that includes API level 32.
2. Clone the repository and open its root folder in Android Studio.
3. Let Gradle sync (the project ships the Gradle 7.3.3 wrapper).
4. Run the `app` configuration on an emulator or a device with Android 5.0 (API 21) or newer.

Notes:

- The app needs internet access and a reachable backend at the base URL above.
- Trailer playback uses the YouTube Android Player API, which relies on the YouTube app being installed on the device, and a YouTube API key: put `YOUTUBE_API_KEY=<your key>` in `local.properties` (git-ignored); the build passes it to `BuildConfig.YOUTUBE_API_KEY`.

## Author

Abdelrahman Abdelrahman — https://abdelrahman.eu
