# Murshid App

[![Flutter](https://img.shields.io/badge/Flutter-3.10.4-blue?logo=flutter)](https://flutter.dev)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-iOS%20|%20Android%20|%20Web-lightgrey)](https://flutter.dev)

Murshid is a comprehensive **lecture and course management application** designed to streamline communication and coordination between professors and students. The app enables professors to create courses, manage schedules, track student attendance, and send notifications, while students can view their schedules, enroll in courses, and receive important updates.

## 🎥 Demo Video

Watch the Murshid App in action:

https://github.com/ragabeid519/murshid_app/raw/master/assets/videos/murshid_app_video.mp4

**Video Highlights:**
- User authentication (Professor & Student sign up/login)
- Course management and enrollment
- Schedule viewing and management
- Real-time notifications
- Location-based attendance tracking

## 📱 Features

### For Professors
- **Course Management** - Create and manage multiple courses with ease
- **Room Assignment** - Assign and manage lecture rooms for each course
- **Student Management** - Track and manage enrolled students
- **Schedule Management** - Create and organize course schedules
- **Real-time Notifications** - Send alerts and announcements to students
- **Attendance Tracking** - Monitor student attendance with geolocation verification

### For Students
- **Course Selection** - Browse and enroll in available courses
- **Schedule Viewing** - Access complete course schedules and timings
- **Smart Notifications** - Receive real-time updates about lectures and changes
- **Location-based Check-in** - Check in to lectures using geolocation
- **Offline Support** - Access downloaded content even without internet

### Core Features
- 🔐 **Secure Authentication** - Email/password authentication with Supabase
- 🌍 **Multi-language Support** - Arabic and English interfaces
- 📍 **Geolocation Services** - GPS-based lecture location verification
- 🔔 **Push Notifications** - Real-time alerts and reminders
- 📊 **Offline Capability** - App works offline with local storage
- 🎨 **Modern UI** - Clean, intuitive interface with Material Design

## 🛠️ Technology Stack

| Technology | Purpose |
|-----------|---------|
| **Flutter** | Cross-platform mobile framework |
| **Dart** | Programming language |
| **Supabase** | Backend, authentication, and database |
| **GetX** | State management and routing |
| **Awesome Notifications** | Push notification system |
| **Geolocator & Geocoding** | Location services |
| **Connectivity Plus** | Network connectivity detection |
| **GetStorage** | Local data persistence |
| **Google Nav Bar** | Bottom navigation UI |

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Flutter SDK** (v3.10.4 or higher) - [Install Flutter](https://flutter.dev/docs/get-started/install)
- **Dart SDK** (v3.10.4 or higher)
- **Android Studio** or **Xcode** (for iOS development)
- **Git** for version control
- A **Supabase** account - [Get Started with Supabase](https://supabase.com)

## ⚙️ Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/ragabeid519/murshid_app.git
cd murshid_app
```

### 2. Install Dependencies
```bash
flutter pub get
```

### 3. Configure Supabase (if needed)
Update the Supabase credentials in `lib/main.dart`:
```dart
await Supabase.initialize(
  url: 'your_supabase_url',
  anonKey: 'your_supabase_anon_key',
);
```

### 4. Initialize Date Formatting (Arabic Support)
```bash
flutter pub global activate intl_utils
```

### 5. Run the App
```bash
# Run on Android emulator
flutter run

# Run on iOS simulator
flutter run -d "iPhone 15"

# Run on physical device
flutter run
```

## 📂 Project Structure

```
lib/
├── main.dart                          # App entry point
├── constants/
│   ├── app_colors.dart                # Color scheme
│   └── ...
├── controllers/
│   ├── auth_controller.dart           # Authentication logic
│   ├── course_creation_controller.dart
│   ├── professor_controller.dart
│   ├── schedule_controller.dart
│   └── ...
├── models/                            # Data models
├── services/
│   ├── auth_service.dart              # Firebase/Supabase auth
│   ├── course_service.dart            # Course operations
│   ├── notification_service.dart      # Push notifications
│   ├── room_service.dart              # Room management
│   ├── student_management_service.dart
│   ├── connectivity_service.dart      # Network detection
│   └── ...
└── view/
    ├── login_screen.dart
    ├── signup_screen.dart
    ├── professor_home_screen.dart
    ├── student_home_screen.dart
    ├── course_selection_screen.dart
    ├── add_course_screen.dart
    ├── full_schedule_screen.dart
    └── ...
```

## 🔐 Authentication Flow

1. **Sign Up** - Create new professor or student account
2. **Login** - Authenticate with email and password
3. **Role Selection** - Choose between professor or student interface
4. **Session Management** - Automatic session persistence with GetStorage

## 📡 API & Backend

This app uses **Supabase** as the backend:
- **Database** - PostgreSQL for storing courses, schedules, students, and attendance
- **Authentication** - Built-in email/password and OAuth support
- **Real-time Updates** - Real-time database subscriptions for live notifications

### API Endpoints (via Supabase)
- `/courses` - Course management
- `/rooms` - Room information
- `/schedules` - Schedule data
- `/students` - Student enrollment
- `/notifications` - Notification system

## 🔔 Notifications

Murshid uses **Awesome Notifications** to provide:
- Lecture reminders
- Schedule updates
- Important announcements
- Attendance alerts

**Notification Channels:**
- `alerts` - Critical alerts and updates

## 📍 Location Services

The app integrates **Geolocator** and **Geocoding** for:
- GPS-based lecture attendance verification
- Location-based course discovery
- Address geocoding for rooms/venues

**Permissions Required:**
- `ACCESS_FINE_LOCATION` (Android)
- `NSLocationWhenInUseUsageDescription` (iOS)

## 🌐 Offline Support

Murshid provides offline capabilities:
- **Local Storage** - Courses and schedules cached locally
- **Connectivity Detection** - Automatic online/offline status detection
- **Data Sync** - Automatic sync when connection is restored

## 🎨 UI/UX Features

- **Material Design 3** - Modern, responsive interface
- **Dark/Light Mode Support** - Adaptive theming
- **RTL Support** - Full Arabic language support
- **Smooth Navigation** - GetX-based routing with transitions
- **Google Nav Bar** - Elegant bottom navigation

## 🚀 Building for Production

### Android
```bash
flutter build apk --release
# or for App Bundle
flutter build appbundle --release
```

### iOS
```bash
flutter build ios --release
```

### Web
```bash
flutter build web --release
```

Built files will be in `build/` directory.

## 🐛 Known Issues & Troubleshooting

| Issue | Solution |
|-------|----------|
| Notifications not showing | Check channel permissions in `AndroidManifest.xml` |
| Geolocation not working | Ensure location permissions are granted in app settings |
| Offline sync failing | Check connectivity status and retry when online |
| Supabase connection error | Verify URL and API keys in `main.dart` |

## 📝 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

## 👥 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📞 Support & Contact

For issues, questions, or suggestions:
- 📧 Email: ragabeid5111999@gmail.com
- 🐛 Bug Reports: [GitHub Issues](https://github.com/ragabeid519/murshid_app/issues)
- 💬 Discussions: [GitHub Discussions](https://github.com/ragabeid519/murshid_app/discussions)

## 🔄 Version History

**v0.1.0** - Initial Release
- Basic course management
- Professor and student authentication
- Schedule management
- Notification system
- Location-based features

---

<p align="center">Made with ❤️ for educators and students</p>
