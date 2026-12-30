# Profile Card App





A single-screen responsive Flutter app that displays a styled profile card with a gradient header, circular initials avatar, name, role badge, short bio, and reusable contact rows.

## Preview

&lt;!-- Upload your narrow mobile preview screenshot to the repo root as screenshot.png --&gt;
&lt;p align=&quot;center&quot;&gt;
  &lt;img src=&quot;screenshot.png&quot; alt=&quot;Profile Card App mobile preview&quot; width=&quot;320&quot; /&gt;
&lt;/p&gt;

## Features

- Responsive single-screen layout tailored for narrow mobile screens (`SafeArea`, `SingleChildScrollView`, `ConstrainedBox`, `Expanded`)
- Styled `Card` with rounded corners and a teal-to-navy gradient header
- Circular avatar (`CircleAvatar`) displaying initials inside a white border ring
- Role pill badge and short centered bio
- Reusable `ContactRow` widget for **Email**, **Phone**, and **Location**
- Uses `const` constructors where possible for clean, efficient builds
- Zero third-party package dependencies (runs directly in DartPad)

## Project Structure

```text
profile_card_app/
├── lib/
│   └── main.dart             # Complete Flutter app (DartPad-ready)
├── analysis_options.yaml     # Flutter lint configuration
├── pubspec.yaml              # Package metadata & SDK constraints
├── screenshot.png            # Mobile preview screenshot (add on upload)
└── README.md                 # Project documentation
```

## Run in DartPad

1. Open [dartpad.dev](https://www.google.com/search?q=https%3A%2F%2Fdartpad.dev) and select **New** → **Flutter**.
2. Replace the sample code with the contents of [lib/main.dart](https://www.google.com/search?q=lib%2Fmain.dart).
3. Click **Run**.
4. *(Optional)* Edit the `ProfileCard` parameters inside `ProfileScreen` (`initials`, `name`, `role`, `bio`, `email`, `phone`, `location`) to personalize the card.

## Run Locally

```bash
git clone https://github.com/MohamedImthiyas-M/profile_card_app.git
cd profile_card_app
flutter pub get
flutter run
```

## Widget Breakdown

| Widget | Purpose |
| :--- | :--- |
| `ProfileCardApp` | Configures the Material 3 theme and sets `ProfileScreen` as home |
| `ProfileScreen` | Provides the `Scaffold`, `AppBar`, scrolling, and `maxWidth: 380` constraint |
| `ProfileCard` | Renders the card header, `CircleAvatar`, name, role badge, bio, and contact section |
| `ContactRow` | Reusable row widget with an icon badge, muted label, and overflow-safe text |

## Requirements Checklist

- [x] Uses `Column`, `Row`, `Container`, and `Text` widgets
- [x] Circular avatar with initials (`CircleAvatar`)
- [x] Styled contact rows with icons (`ContactRow` reusable widget)
- [x] Works cleanly on narrow mobile screens
- [x] Uses `const` constructors where possible

## What Is a Widget?

A widget is the fundamental building block of a Flutter user interface that describes how a piece of the screen should look and behave based on its configuration and state.
