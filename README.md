# Ticket Hub

A trip booking mobile app built with Flutter. Travelers search for bus, mini-van and train trips between cities, pick their seats, pay in the app, and keep track of their bookings.

The app supports Arabic and English.

## Features

- **Accounts:** onboarding, sign-up, login, OTP verification, and password reset.
- **Search:** one-way or round-trip search by departure city, arrival city, date, and number of travelers, filtered by bus, mini-van or train.
- **Booking:** search results, trip details and policies, seat selection, and booking.
- **Private trips:** a separate flow for booking a private ride.
- **Payment:** in-app payment through a web view.
- **Wallet:** balance, recharge, and transaction history.
- **Points:** a loyalty points screen.
- **My trips:** upcoming and previous trips with their status.
- **Profile:** edit profile details and photo, and switch language.

## Tech Stack

| Area | Tools |
|---|---|
| Framework | Flutter, Dart (SDK 3.5.4 or later) |
| State management | Provider |
| Networking | http (REST API) |
| Local storage | shared_preferences |
| Localization | flutter_localizations, intl (`.arb` files for Arabic and English) |
| UI | flutter_svg, shimmer, pinput |
| Other | webview_flutter, image_picker |

## Project Structure

```
lib/
├── constant/     # Colors and shared widgets
├── controller/   # Providers: auth, booking, trips, wallet, points, profile
├── model/        # API response models
├── views/        # Screens grouped by feature
├── l10n/         # Arabic and English strings
└── generated/    # Generated localization code
```

## Getting Started

You need the Flutter SDK (Dart 3.5.4 or later).

```bash
git clone https://github.com/nour283/ticket_hub.git
cd ticket_hub
flutter pub get
flutter run
```

## Author

**Nourhan Mohamed** · [Portfolio](https://nourhan-portfolio-sage.vercel.app) · [LinkedIn](https://www.linkedin.com/in/nourhan-mohamed-baa440254/)
