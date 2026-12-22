<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Setrum: animated electric car companion app

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Setrum is a companion app for an electric car. One screen switches between lock, charge, temperature and tyre views, and each switch animates the car image and the controls around it.

**Product form:** a mobile app for Android and iOS. It is an animation study inspired by EV companion apps, not connected to any car.

## Table of contents

- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Background

Companion apps show state changes, such as doors locking or the battery charging, through motion. This project builds those transitions by hand with AnimationController and SVG assets.

## Features

**Controls**
- Lock and unlock doors, bonnet and boot.
- Battery charge view.
- Temperature with cool and heat modes.
- Tyre pressure view.

**Motion**
- Animated transitions between tabs with AnimationController.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter screens"]
    S --> W["Shared widgets and theme"]
    S --> D["Sample data in Dart<br/>no back end"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=2.12.0 <3.0.0`) |
| Interface | flutter_svg |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A UI slicing project for practice and portfolio. Screens run on static sample data: there is no back end, real sign-in or payment, and the code is not production ready.

## Getting started

### Requirements

- Flutter 2.0 (Dart SDK `>=2.12.0 <3.0.0`). Flutter 3.10 and newer ship Dart 3, so raise the SDK constraint in `pubspec.yaml` first to build with a current Flutter.

### Run

```bash
git clone https://github.com/Rizky28eka/setrum.git
cd setrum
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
