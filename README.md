<div align="center">

# Infinite Scroll Feed — Flutter BLoC & Dio Architecture

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.6%2B-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev)
[![BLoC](https://img.shields.io/badge/flutter__bloc-9.0-00D2FF?style=for-the-badge&logoColor=080B11)](https://bloclibrary.dev)
[![Dio](https://img.shields.io/badge/Dio-5.7-0284C7?style=for-the-badge&logoColor=white)](https://pub.dev/packages/dio)

**Production-style Flutter application demonstrating infinite-scroll pagination, `flutter_bloc` + `bloc_concurrency` event throttling, typed `Dio` networking with custom exception handling, and cached image rendering.**

</div>

---

## Highlights

- **Reactive BLoC Architecture (`flutter_bloc` + `equatable`):** Predictable unidirectional state flow (`PostBloc`, `PostEvent`, `PostState`) with a global `BlocObserver` for lifecycle logging and debugging.
- **Event Concurrency Control (`bloc_concurrency`):** Throttled/droppable pagination events prevent duplicate API calls during rapid scrolling.
- **Structured Networking Layer (`dio`):** Centralized `ApiService`, dedicated `PostDataApi`, and typed `ApiException` error mapping for clean UI recovery states.
- **Performance-Optimized Feed UI:** Smooth infinite scrolling with `cached_network_image`, reusable `PostItem` cards, and dedicated `LoadingWidget` indicators.

---

## Project Structure

```text
lib/
├── bloc/
│   ├── post_bloc.dart          # Paginated feed state machine
│   ├── post_event.dart         # Fetch / refresh events
│   └── post_state.dart         # Equatable feed states
├── helpers/
│   └── bloc_observer.dart      # Global BLoC transition & error observer
├── models/
│   └── post_model.dart         # Typed Post data model
├── network/
│   ├── api/
│   │   └── post_data_api.dart  # Endpoint abstraction for paginated posts
│   └── service/
│       ├── api_service.dart    # Configured Dio HTTP client
│       └── api_exception.dart  # Structured network error handling
├── utils/
│   └── constant/
│       ├── app_color.dart      # Theme color tokens
│       └── app_url.dart        # API base URL & routes
├── views/
│   ├── pages/
│   │   └── post_page.dart      # Infinite-scroll feed screen
│   └── widgets/
│       ├── post_item.dart      # Post card component
│       └── loading_widget.dart # Pagination loading indicator
└── main.dart
```

---

## Getting Started

```bash
git clone https://github.com/MIshaqButt/Infinite_Assessment.git
cd Infinite_Assessment
flutter pub get
flutter run
```

---

## Author

**M Ishaq Butt** — Senior Mobile Application Engineer (Flutter)  
[Portfolio](https://mishaqbutt-portfolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/mishaqbutt) · [GitHub](https://github.com/MIshaqButt)
