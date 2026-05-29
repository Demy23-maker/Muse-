# 🎵 Muse - Offline Music Player

A Flutter music application that allows you to download and play MP3 files offline with an intuitive interface.

## ✨ Features

- 🎶 **Local Library** - Browse songs stored on your device
- ⬇️ **Download Management** - Download songs for offline playback
- 🎧 **Offline Playback** - Play downloaded songs without internet
- ❤️ **Favorites** - Mark your favorite songs
- 📊 **Storage Management** - Track storage usage
- 🎨 **Dark Theme** - Beautiful dark UI with deep purple accents

## 📦 Dependencies

```yaml
flutter
on_audio_query: ^2.9.0
permission_handler: ^11.4.4
just_audio: ^0.9.36
path_provider: ^2.1.1
dio: ^5.3.1
intl: ^0.19.0
provider: ^6.0.0
sqflite: ^2.3.0
connectivity_plus: ^5.0.0
```

## 🚀 Getting Started

### Prerequisites
- Flutter SDK (3.0.0 or higher)
- Android SDK or iOS development setup

### Installation

1. Clone the repository
```bash
git clone https://github.com/Demy23-maker/Muse-.git
cd Muse-
```

2. Install dependencies
```bash
flutter pub get
```

3. Run the app
```bash
flutter run
```

## 📁 Project Structure

```
lib/
├── main.dart                 # App entry point & HomeScreen
├── models/
│   └── download_model.dart   # DownloadedSong & DownloadProgress models
├── services/
│   ├── database_service.dart # SQLite database management
│   └── download_service.dart # MP3 download & storage handling
```

## 🎯 Key Features Explained

### Local Library Tab
- View all songs stored on your device
- Tap any song to play it immediately
- Displays album artwork when available

### Downloads Tab
- View all downloaded songs
- Play offline without internet connection
- Manage favorites
- Delete songs to free up storage

### Now Playing Widget
- Shows current song information
- Play/Pause controls
- Album artwork display

## 🔧 Configuration

### Permissions Required

Update `android/app/src/main/AndroidManifest.xml`:
```xml
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.INTERNET" />
```

Update `ios/Runner/Info.plist`:
```xml
<key>NSLocalNetworkUsageDescription</key>
<string>This app needs access to your music library</string>
<key>NSBonjourServiceTypes</key>
<array>
  <string>_http._tcp</string>
</array>
```

## 📱 Usage

1. **Browse Library** - Select the "Library" tab to see all local songs
2. **Play Music** - Tap any song to start playing
3. **Download** - Use the Downloads feature to cache songs (coming soon)
4. **Manage Downloads** - View, favorite, and delete downloaded songs from the "Downloads" tab

## 🛣️ Roadmap

- [ ] Add download queue with batch downloading
- [ ] Implement playlist creation
- [ ] Add search and filter functionality
- [ ] Shuffle and repeat modes
- [ ] Equalizer controls
- [ ] Song recommendations
- [ ] Cloud sync for favorites
- [ ] Share songs feature

## 🐛 Known Issues

- Downloads tab requires integration with a music API/source
- Album artwork not available for all songs

## 📝 Contributing

Feel free to fork and submit pull requests for any improvements!

## 📄 License

This project is open source and available under the MIT License.

## 👤 Author

**Demy23-maker**
- GitHub: [@Demy23-maker](https://github.com/Demy23-maker)

## 🙏 Acknowledgments

- Flutter team for the amazing framework
- on_audio_query for local music library access
- just_audio for audio playback
- dio for HTTP downloading

---

**Made with ❤️ for music lovers**
