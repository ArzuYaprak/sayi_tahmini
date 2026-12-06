# Number Guessing Game

Flutter number guessing game with five attempts, directional hints and a result screen.

**Türkçe:** 0–100 arasında üretilen sayıyı beş denemede bulmaya dayalı Flutter oyunu.

## Technology

Flutter · Dart · dart:math

## What it demonstrates

- Generate a random integer from 0 to 100.
- Track five attempts and show higher/lower hints.
- Navigate to a win/loss screen and start another round.

## Getting started

Use a Flutter SDK whose bundled Dart version satisfies `>=3.3.1 <4.0.0` (see `pubspec.yaml`). Select a Flutter device or emulator. 

```sh
flutter pub get
flutter run
```

Keep the asset folders in the repository; they are declared in `pubspec.yaml`.

## Code map

- [`lib/tahminEkrani.dart`](<lib/tahminEkrani.dart>): random number, attempts and comparison logic
- [`lib/ResultScreen.dart`](<lib/ResultScreen.dart>): win/loss display
- [`lib/main.dart`](<lib/main.dart>): home screen

## Current scope

A small state and navigation exercise. The current guess handler uses `int.parse` without input validation; nonnumeric input can throw an exception.
