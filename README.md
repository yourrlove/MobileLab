# MobileLab

Android development lab exercises, written in Kotlin (with some Java), collected in
one repository.

| Folder | What it is |
|---|---|
| `LAB1` | Sentiment demo — a small UI that classifies typed text with keyword rules and switches layout/image accordingly |
| `LAB2` | Networking/UI exercise built on the same sentiment UI — API service + models |
| `Lab3` | News app — Retrofit `NewsAPIService`, paging source/repository, ViewModel, article list + detail |
| `DictionaryLab4` | Dictionary lookup app — `DictionaryContract` + SQLite `DictionaryDbHelper`, `LookupFragment` and a words adapter |
| `MovieLab4` | Movie search app — Retrofit client, `SearchFragment` |
| `LAB5_Alarm` | Alarm app with Room (`AlarmDao`, `AlarmDatabase`) and a `BootReceiver` to restore alarms |
| `Lab5_AsyncTask` | Services/background-work lab — `MainActivity` with a bound service and a foreground service |
| `FlappyBird` | Flappy Bird clone built as an Android game |
| `PhoBERT-API` | Copy of the PhoBERT sentiment Flask API used alongside the labs |

## Tech stack

Kotlin · Java · Android SDK · Jetpack (ViewModel, Room, Paging) · Retrofit ·
Material components

## Running

Each folder is its own Gradle project. Open the one you want in Android Studio, or:

```bash
cd DictionaryLab4
./gradlew assembleDebug
```

(On Windows use `gradlew.bat`.)

## License

MIT
