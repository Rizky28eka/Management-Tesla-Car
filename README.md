# Tesla Car Management UI (Flutter)

An animated Flutter dashboard for controlling an electric car, inspired by EV companion apps. Built with `AnimationController` and SVG assets.

📸 [See it on Instagram](https://www.instagram.com/p/CzGiA47yG6S/)

## Screens (bottom navigation)

| Tab | What it shows |
|---|---|
| Lock | Tap each door to lock or unlock it, with animated lock icons |
| Battery | Animated battery level and charging status |
| Temperature | Cool / heat mode switch with glow effect and temperature control |
| Tyres | Pressure (psi) and temperature cards for all four tyres, low-pressure warning |

## Tech

Flutter 3.13 (via [FVM](https://fvm.app)) · Dart · `flutter_svg`

## Run locally

```bash
git clone https://github.com/Rizky28eka/Management-Tesla-Car.git
cd Management-Tesla-Car
flutter pub get
flutter run
```

## Structure

```
lib/home_controller.dart        state for doors, tabs, temperature, tyres
lib/pages/home_screen.dart      main screen and animations
lib/pages/components/           battery, door lock, temp, tyre widgets
lib/models/TyrePsi.dart         tyre data model
assets/icons, assets/images     SVG icons and glow images
```

## Author

Made by **Rizky Eka Haryadi** · [heyeka.io](https://heyeka.io) · [GitHub](https://github.com/Rizky28eka)

If this helped you, a ⭐ on the repo is appreciated.
