<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Kelasku: e-learning app

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Kelasku is an e-learning interface. A welcome screen leads to a home page with course categories such as programming, UI/UX design, graphic design and finance, with a bottom bar for favourites, messages and profile.

**Product form:** a mobile app for Android and iOS. It is a UI study with sample courses.

## Table of contents

- [Screenshots](#screenshots)
- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Screenshots

|   |   |
|---|---|
| <img src="https://i.postimg.cc/SspqV0Jd/Jepretan-Layar-2023-06-16-pukul-21-24-55.png" alt="Kelasku 1" width="200" /> | <img src="https://i.postimg.cc/GtLRwkPs/Jepretan-Layar-2023-06-16-pukul-21-25-01.png" alt="Kelasku 2" width="200" /> |

Demo video: [Instagram](https://www.instagram.com/p/Ctjfo63B7Sx/)

## Background

This project practises a welcome screen and a category-driven home page, with an animated bottom bar from bottom_navy_bar.

## Features

**Learning**
- Welcome screen.
- Home with course categories.
- Animated bottom bar for Home, Favorite, Messages and Profile.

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
| Language and framework | Flutter, Dart (SDK `>=2.18.2 <3.0.0`) |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A UI slicing project for practice and portfolio. Screens run on static sample data: there is no back end, real sign-in or payment, and the code is not production ready.

## Getting started

### Requirements

- Flutter 3.3 (Dart SDK `>=2.18.2 <3.0.0`). Flutter 3.10 and newer ship Dart 3, so raise the SDK constraint in `pubspec.yaml` first to build with a current Flutter.

### Run

```bash
git clone https://github.com/Rizky28eka/kelasku.git
cd kelasku
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
