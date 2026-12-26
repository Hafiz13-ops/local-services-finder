# Local Services Finder Advanced

A Flutter mobile app that helps customers find trusted local service providers — such as plumbers, electricians, carpenters and cleaners — and book their services with confidence. This is the advanced version of the Local Services Finder project, with verified providers, customer details, ratings and reviews.

The Flutter project files are in `local_services_finder_advanced.zip` — download and extract it to view/run the project.

## Features

- **Provider enrollment** — service providers can register/enrol themselves in the app by providing their details, including CNIC and phone number.
- **CNIC Verified badge** — enrolled providers who provide a CNIC are shown with a "CNIC Verified" badge so customers can trust them. For privacy, the CNIC is only ever displayed masked (partially hidden) in the app.
- **Customer details before booking** — customers must enter their name and phone number before making a booking, so providers know who booked them and can contact them.
- **Ratings and reviews/feedback** — customers can rate providers and leave reviews/feedback, helping others choose the best provider.
- **Call / WhatsApp contact** — contact a provider directly by phone call or WhatsApp from their profile.
- **Booking requests** — send a booking request to a provider for the service you need.
- **Search, filter and sort** — search providers by name or service, filter by category, and sort the results (e.g. by rating).
- **Favorites** — save your favourite providers for quick access later.
- **SQLite local database** — providers, bookings, ratings and favorites are stored locally on the device using SQLite.

## How to Run

1. Download `local_services_finder_advanced.zip` from this repository.
2. Extract the zip file.
3. Open the extracted project folder in Android Studio.
4. Run `flutter pub get` to install dependencies.
5. Run `flutter run` (or press the Run button in Android Studio) with an emulator or a connected device.

## Screens

- **Home** — browse, search, filter and sort service providers.
- **Provider Detail** — view provider information, CNIC Verified badge (masked CNIC), ratings and reviews; call, WhatsApp or book the provider.
- **Add Provider** — provider enrollment form with CNIC and phone number.
- **Booking** — enter customer name and phone number and send a booking request.
- **Favorites** — view your saved favourite providers.

## Output Screens

### Home
![Home](screenshots/screen1-home-cropped.png)

### Provider Detail
![Provider Detail](screenshots/screen2-provider-detail-cropped.png)

### Add Provider
![Add Provider](screenshots/screen3-add-provider-cropped.png)

## Tech Used

- **Flutter** — cross-platform UI framework
- **Dart** — programming language
- **SQLite (sqflite)** — local database storage
- **url_launcher** — phone calls and WhatsApp links
