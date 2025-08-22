# Flutter Business Card App

This project is a **simple Flutter business card application**.  
It demonstrates the use of Flutter widgets to build a clean personal profile card UI.

---

## ✨ Features
- Displays a profile picture using `CircleAvatar`.
- Shows name and profession with custom fonts.
- Includes a divider for clean separation.
- Contact information displayed inside `Card` widgets:
  - Phone number with an icon
  - Email address with an icon
- Responsive design using `SafeArea` and `Column` with centered alignment.

---

## 📂 Project Structure
```
lib/
 └── main.dart   # Entry point of the Flutter app
assets/
 └── images/
     └── angela.jpg   # Profile picture used in CircleAvatar
pubspec.yaml     # Defines fonts, assets, and dependencies
```

---

## 🛠 Requirements
- **Flutter SDK** (latest stable version recommended)
- A connected device or emulator
- Custom fonts defined in `pubspec.yaml`:
  - `Pacifico`
  - `Source Sans Pro`

Example snippet for `pubspec.yaml`:
```yaml
flutter:
  uses-material-design: true
  assets:
    - images/angela.jpg

  fonts:
    - family: Pacifico
      fonts:
        - asset: fonts/Pacifico-Regular.ttf
    - family: Source Sans Pro
      fonts:
        - asset: fonts/SourceSansPro-Regular.ttf
```

---

## 🚀 How to Run
1. Clone this repository:
```bash
git clone https://github.com/your-username/flutter-business-card.git
cd flutter-business-card
```

2. Get dependencies:
```bash
flutter pub get
```

3. Run the app:
```bash
flutter run
```

---

## 📱 Example UI
- Profile image displayed in a circular frame.
- Large name text styled with **Pacifico** font.
- Profession displayed below with **Source Sans Pro** font.
- Contact information shown inside Material `Card` widgets.

---

## 📜 License
This project is open-source under the **MIT License**.
