# 🔐 Flutter Login Screen

> Lab Session 12 — Dart Programming Language

A beautiful Flutter Login Screen with animations, validation, and dark theme.

---

## ✨ Features

- 🎨 **Dark theme** with gradient glow effects
- 🔄 **Fade + Slide animations** on screen load
- ✅ **Form validation** (email format, password length)
- 👁️ **Password visibility toggle**
- ☑️ **Remember me** checkbox
- 🔑 **Forgot password** action
- 🌐 **Social login buttons** (Google, GitHub)
- ⏳ **Loading indicator** during sign in
- 📱 **Responsive layout** for all screen sizes

---

## 📁 Project Structure

```
flutter_login/
├── lib/
│   ├── main.dart                  # App entry point
│   ├── theme/
│   │   └── app_theme.dart         # Colors & ThemeData
│   └── screens/
│       ├── login_screen.dart      # Login UI + logic
│       └── home_screen.dart       # Screen after login
└── pubspec.yaml
```

---

## 🚀 Getting Started

```bash
# Install dependencies
flutter pub get

# Run app
flutter run
```

---

## 🎨 Design

| Element | Value |
|---------|-------|
| Theme | Dark |
| Primary | `#6C63FF` (Purple) |
| Accent | `#FF6584` (Pink) |
| Background | `#0F0E17` |
| Font | Space Grotesk + Inter (Google Fonts) |

---

## 📋 Validation Rules

| Field | Rule |
|-------|------|
| Email | Required, valid email format |
| Password | Required, minimum 6 characters |
