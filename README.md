# Profile Card App (Project 01 | Flutter)

A single-screen Flutter app that displays a responsive profile card with a gradient header, circular initials avatar, name, role badge, short bio, and reusable styled contact rows.

## Project Structure

```text
profile_card_app/
├── lib/
│   └── main.dart          # Complete app (also DartPad-ready)
├── analysis_options.yaml  # Standard Flutter lint rules
├── pubspec.yaml           # Project metadata & SDK constraints
└── README.md              # Setup & submission guide
```

## How to Run in DartPad (Recommended by Guide)

1. Go to [dartpad.dev](https://dartpad.dev) and choose **New** → **Flutter**.
2. Delete the default sample code.
3. Copy and paste the full contents of `lib/main.dart` (no external packages needed).
4. Update the placeholder profile details (`initials`, `name`, `role`, `bio`, `email`, `phone`, `location`) inside `ProfileScreen` with your own details or fictional details.
5. Click **Run**.
6. Resize the preview pane to a narrow phone width and take a screenshot for submission.
7. Click **Share** to generate your DartPad share link.

## How to Run Locally with Flutter SDK

```bash
cd profile_card_app
flutter pub get
flutter run
```

## Requirements Checklist

- [x] Uses `Column`, `Row`, `Container`, and `Text` widgets
- [x] Circular avatar with initials (`CircleAvatar`)
- [x] Styled contact rows with icons (`ContactRow` reusable widget)
- [x] Responsive layout for narrow screens (`SafeArea`, `SingleChildScrollView`, `ConstrainedBox`, `Expanded`)
- [x] Uses `const` constructors where possible

## What Is a Widget? (Submission Sentence)

A widget is the fundamental building block of a Flutter user interface that describes how a piece of the screen should look and behave based on its current configuration and state.
