<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Rumahin: property marketplace app

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Rumahin is a property marketplace interface. Users pick a role, log in, browse houses, apartments, villas, offices and land by category, open a listing, track a portfolio and use financial calculators.

**Product form:** a mobile app for Android and iOS. It is a UI study with sample listings, not a property service.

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

Property apps mix browsing with money questions. This project slices both sides, the listing catalogue and an investor portfolio with calculators and a financial report.

## Features

**Browse**
- Landing page, role selector and login.
- Home with carousel and categories such as House, Apartment, Penthouse Villa, Office Building and Open Land.
- Listing detail and favourites.

**Portfolio**
- Portfolio list and portfolio detail.
- Financial calculator and financial report.
- Profile with notifications, language, password and help.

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
| Language and framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |
| Interface | Google Fonts, carousel_slider |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A UI slicing project for practice and portfolio. Screens run on static sample data: there is no back end, real sign-in or payment, and the code is not production ready.

## Getting started

### Requirements

- Flutter 3.10 or a later 3.x release (Dart SDK `>=3.0.2 <4.0.0`)

### Run

```bash
git clone https://github.com/Rizky28eka/rumahin.git
cd rumahin
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
