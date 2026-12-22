# VYO World — Flutter Mobile Application (`m_vyo`)

**Package name:** `vyo_pushtimarg`  
**Description:** VYO World mobile application built with Flutter and GetX.  
**Version:** `1.0.0+1` (`pubspec.yaml`) · Android `versionCode = 4`, `versionName = "1.0.4"` (`android/app/build.gradle.kts`)

---

## Table of Contents

1. [Tech Stack & Key Dependencies](#tech-stack--key-dependencies)
2. [Prerequisites & Getting Started](#prerequisites--getting-started)
3. [Project Structure](#project-structure)
4. [Architecture, Startup Flow (`main.dart` & `SplashView`)](#architecture-startup-flow-maindart--splashview)
5. [Navigation & Routes](#navigation--routes)
6. [API, Environments (`dev` / `uat` / `prod`), Auth & Encryption](#api-environments-dev--uat--prod-auth--encryption)
7. [Localization, Language Switching & Version Caching](#localization-language-switching--version-caching)
8. [Assets, Theme & UI Widgets](#assets-theme--ui-widgets)
9. [Platform Configuration (Android & iOS)](#platform-configuration-android--ios)
10. [Linting & Testing](#linting--testing)

---

## Tech Stack & Key Dependencies

- **Framework:** Flutter (Material Design, `uses-material-design: true`, `generate: true`)
- **Dart SDK:** `>=3.0.0 <4.0.0`
- **State Management & Routing:** `get: ^4.6.6` (GetX)
- **Networking & Logging:** `dio: ^5.9.0`, `http: ^1.6.0`, `talker_flutter: ^4.4.8`, `logger: ^2.6.0`
- **Connectivity & Device Info:** `connectivity_plus: ^6.1.0`, `internet_connection_checker_plus: ^2.7.2`, `device_info_plus: ^11.2.0`, `package_info_plus: ^8.1.2`, `android_id: ^0.5.1`
- **Security & Persistence:** `encrypt: ^5.0.3`, `shared_preferences: ^2.3.4`, `permission_handler: ^11.4.0`
- **Localization:** `flutter_localizations` (SDK), `flutter_localization: ^0.3.3`, `intl: ^0.20.2`
- **Media & Content:** `omni_video_player: ^2.3.22`, `youtube_player_flutter: ^9.1.3`, `audioplayers: ^6.5.1`, `volume_controller: ^3.4.0`, `syncfusion_flutter_pdfviewer: ^31.1.21`, `cached_network_image: ^3.4.1`, `flutter_cache_manager: ^3.4.1`, `flutter_widget_from_html_core: ^0.17.2`, `html: ^0.15.6`, `webview_flutter: ^4.13.0`, `heif_converter: ^1.0.1`
- **UI & Animations:** `google_fonts: ^6.3.0`, `font_awesome_flutter: ^11.0.0`, `lottie: ^3.3.1`, `shimmer: ^3.0.0`, `carousel_slider: ^5.1.1`, `dropdown_button2: ^2.3.9`, `dropdown_search: ^6.0.2`, `searchable_dropdown_widget: ^0.3.0`, `searchfield: ^1.4.0`, `animated_widgets: ^1.1.0`, `flutter_confetti: ^0.5.1`, `toastification: ^3.2.0`, `visibility_detector: ^0.4.0+2`, `share_plus: ^11.1.0`, `url_launcher: ^6.3.2`, `cupertino_icons: ^1.0.8`
- **Dev Dependencies:** `flutter_test` (SDK), `flutter_lints: ^5.0.0`, `flutter_launcher_icons: ^0.14.1`

---

## Prerequisites & Getting Started

1. **Install Flutter & Dart** compatible with Dart SDK `>=3.0.0 <4.0.0`.
2. **Install dependencies:**
   ```bash
   flutter pub get
   ```
3. **Generate localizations** (configured via `generate: true` in `pubspec.yaml`):
   ```bash
   flutter gen-l10n
   ```
4. **Run the app:**
   ```bash
   flutter run
   ```
5. **Release builds:**
   ```bash
   flutter build apk --release
   flutter build appbundle --release
   ```
6. **Analyze & test:**
   ```bash
   flutter analyze
   flutter test
   ```

---

## Project Structure

```text
flutter/m_vyo/
├── android/                  # Android Gradle project (com.vyo.pushtimarg)
├── ios/                      # iOS Xcode project (com.vyo.pushtimarg)
├── assets/
│   ├── icons/                # otp-code.png
│   ├── images/               # app_logo.png, toran.png, pray.png, daily_pranali_header.png, seva_pranalika.png
│   └── lottie/               # Lottie JSON animations (success, alert, lock, NoInternet, audio_visualizer, etc.)
├── lib/
│   ├── main.dart             # App entry point (runZonedGuarded, GetMaterialApp, global DI)
│   ├── const/                # App constants, colors, assets, strings, logger, theme
│   ├── controller/           # Global GetX controllers (API, home/session, language, dynamic locale)
│   ├── l10n/                 # ARB & generated AppLocalizations (app_en.arb)
│   ├── localization/         # Dynamic API-driven localization delegate
│   ├── model/                # 19 API request/response DTO models
│   ├── navigation/           # GetX Routes & Pages (routes.dart, pages.dart)
│   ├── utility/              # API endpoints, Dio interceptor, AES encrypt/decrypt, LocalDB, NetworkService, validators
│   ├── view/                 # Feature screens and per-screen GetX controllers
│   └── widget/               # 22 reusable UI widgets, country pickers, dialogs, shimmer, scaffolds
├── test/
│   └── widget_test.dart      # Default smoke test placeholder
├── analysis_options.yaml     # Includes package:flutter_lints/flutter.yaml
└── pubspec.yaml              # Package manifest, dependencies, assets, launcher icon config
```

### Key `lib/` Modules

- **`lib/const/`**:
  - `app_constant.dart` (`appIsLive`, `isDisplayLogs`), `app_color.dart`, `app_assets.dart`, `app_string.dart`, `theme.dart` (`Themes.lightTheme`), `logger.dart`, and `constant.dart` (barrel export).
- **`lib/controller/`**:
  - `api_controller.dart`: Central API client methods and token-refresh retry queue (`_handleUnauthorizedAndRetry`, `_pendingRequests`).
  - `home_controller.dart`: Global user/session/device/version state (including `isAccountReview` flag).
  - `language_controller.dart`: Locale selection and persistence via `SharedPreferences`.
  - `dynamic_locale_controller.dart`: Fetches dynamic UI labels from `common/labels`, caches them in `LocalDB`, and exposes `trApi(key, params)`.
- **`lib/view/` (Feature Screens & Controllers)**:
  - `splash/splash_view.dart`: Animated splash screen, internet check, app version check, language & auth routing.
  - `language/`: Language selection (`language_selection_view.dart`).
  - `login/`, `sign_up/`, `otp/`: Sign-in, registration, and OTP verification (`VerifyOtpView`).
  - `forgot_password/`: Forgot password, OTP verification, and reset password flows.
  - `change_password/`: Change password screen.
  - `home/`: 4-tab main shell (`home_view.dart`) — **Dashboard**, **Category**, **Practice/Habits**, and **Menu/Settings**.
  - `dashboard/`: Image sliders, HTML content sections, and Daily Seva Pranalika.
  - `category_list/` & `sub_category/`: Media categories and subcategories.
  - `media/`:
    - `audio_list/`: Audio listing and playback (`audioplayers`, `volume_controller`).
    - `image_list/`: Image gallery and preview (`cached_network_image`, `image_preview_view.dart`).
    - `pdf_list/`: PDF listing and viewer (`syncfusion_flutter_pdfviewer`).
    - `video_list/`: Video listing and playback (`omni_video_player`, `youtube_player_flutter`, `unified_video_player_view.dart`).
  - `habit/`: Pushti Practices / Habits tracking (`habit_view.dart`).
  - `survey/`: Multi-step survey flow (`questions_page.dart`, `questions_screen.dart`, `survey_controller.dart`, `survey_success/`).
  - `user_details/`: User profile view and updates.
  - `settings/`: App settings and preferred language settings.
  - `contact_us/`: Contact Us / query submission.
- **`lib/model/`**:
  - 19 strongly-typed models covering auth (`login_response_model.dart`, `send_otp_response_model.dart`), locations (`country_list_response_model.dart`, `state_list_response_model.dart`, `city_list_response_model.dart`), localization (`language_model.dart`, `dynamic_label.dart`), dashboard & media (`dashboard_image_slider_response_model.dart`, `dashboard_html_content_response_model.dart`, `daily_seva_pranalika_response_model.dart`, `category_list_response_model.dart`, `media_list_response_model.dart`), practices & surveys (`pushti_practices_response_model.dart`, `user_habit_list_response_model.dart`, `survey_question_list_response_model.dart`, `survey_complete_answers_model.dart`), and app/user metadata (`user_profile_details_response_model.dart`, `query_type_response_model.dart`, `version_list_response_model.dart`).

---

## Architecture, Startup Flow (`main.dart` & `SplashView`)

- **Pattern:** GetX (`GetxController`, `GetxService`, `GetView`, `Rx*` observables, `Obx`, `BindingsBuilder`).
- **Bootstrap (`lib/main.dart`):**
  1. Runs inside `runZonedGuarded`.
  2. Calls `WidgetsFlutterBinding.ensureInitialized()`.
  3. Registers global GetX dependencies: `HomeController`, `DynamicLocaleController` (`permanent: true`), `LanguageController` (`permanent: true`), and `NetworkService` (`permanent: true`).
  4. Launches `MyApp` (`ToastificationWrapper` → `GetMaterialApp`) with:
     - `initialRoute: Routes.splash`
     - `locale: controller.locale.value` (loaded from `SharedPreferences` key `"app_language"`, defaulting to `'en'`) and `fallbackLocale: const Locale('en')`
     - `localizationsDelegates`: `DynamicAppLocalizationsDelegate()`, `AppLocalizations.delegate`, and Flutter Material/Widgets/Cupertino delegates
     - `MediaQuery` locking `textScaler` to `TextScaler.linear(1.0)`
- **Splash & Startup Routing (`lib/view/splash/splash_view.dart`):**
  1. Plays a `1500ms` fade + scale animation (`assets/images/app_logo.png`), then waits `400ms` and runs `fetchInternetStatus()`.
  2. Checks connectivity via `ApiServiceInterceptor.checkInternetFunction()`:
     - **Offline:** Sets `homeController.isDisplayInternetConnection.value = true` and displays `CustomNoInternetWidget` with retry.
     - **Online:** Runs `checkStatus()`:
       - Calls `checkDeviceConfig()` and reads `LocalDB().getIsLoggedIn()` + `LocalDB().getIsLanguageSelected()`.
       - **Not logged in (`isLoggedIn != true`):** Calls `apiController.fetchVersionsList(isUserLoggedIn: false, jwtToken: '')`, then navigates to `LoginView` if `isInitialLanguageSelected == true`, otherwise `LanguageSelectionView`.
       - **Logged in (`isLoggedIn == true`):** Calls `apiController.fetchVersionsList(isUserLoggedIn: true, jwtToken: homeController.jwtToken.value)`, fires `apiController.deviceInfo()`, awaits `apiController.getUserProfileByPhoneNumber(...)`, and navigates to `HomeView`.
- **Local Persistence (`lib/utility/local_db.dart`):**
  - `SharedPreferences` wrapper storing JWT token, user profile, selected language ID, cached dynamic labels, content/version timestamps, and device/notification token keys.
- **Connectivity (`lib/utility/network_service.dart`):**
  - Permanent `GetxService` using `connectivity_plus` and `internet_connection_checker_plus`.

---

## Navigation & Routes

Defined in `lib/navigation/routes.dart` (`Routes`, `_Paths`) and `lib/navigation/pages.dart` (`Pages.routes`, 19 `GetPage` entries with `Transition.rightToLeft` at 200ms):

- `/splash` (initial route)
- `/languageselection`
- `/signin`, `/signup`, `/verifyotp`
- `/forgotpassword`, `/forgotpasswordverifyotp`, `/resetpassword`, `/changepassword`
- `/home`
- `/userprofile`, `/preferredlanguage`, `/contactus`
- `/subcategoryView`, `/videos`, `/images`, `/pdf`, `/audio`
- `/surveycompleted`

---

## API, Environments (`dev` / `uat` / `prod`), Auth & Encryption

- **Base URL (`lib/utility/app_api.dart`):**
  ```text
  https://p26blnl8d0.execute-api.ap-south-1.amazonaws.com/${GetApiEnv().getApiEnvironment()}/api/v1/
  ```
- **Switching Between `dev`, `uat`, and `prod` (`lib/utility/app_api.dart` & `lib/const/app_constant.dart`):**
  - `GetApiEnv.getApiEnvironment()` returns:
    1. `'MProduction'` if `homeController.isAccountReview.value == true`
    2. `'prod'` if `appIsLive == true` (in `lib/const/app_constant.dart`)
    3. `'uat'` if `appIsLive == false`
  - **To run against `uat`:** Set `const bool appIsLive = false;` in `lib/const/app_constant.dart`.
  - **To run against `prod`:** Set `const bool appIsLive = true;` in `lib/const/app_constant.dart`.
  - **To run against `dev`:** Return `'dev'` directly inside `GetApiEnv.getApiEnvironment()` in `lib/utility/app_api.dart` (no boolean flag is wired for `dev`).
- **Endpoints (`AppApi`):**
  - Auth: `auth/login`, `auth/sendotp`, `auth/validateotp`, `auth/forgotpassword`, `auth/resetpassword`, `auth/logout`
  - Common: `common/language`, `common/labels`, `common/countries`, `common/statesbycountry`, `common/citybystate`, `common/country-codes`, `common/versions`, `common/app-version`, `common/deviceinfo`, `common/contact_details`, `common/sevapranalika`, `common/querytypelist`, `common/contactus`, `common/changepassword`
  - Users & Practices: `users/profile`, `users/changelanguage`, `users/delete-me`, `practice/pushtipractices`
  - Dashboard & Media: `dashboard/sections`, `dashboard/sliders`, `media/categories`, `media/subcategory`
  - Surveys: `survey/surveydetail`, `survey/surveycomplete`
- **Encryption (`lib/utility/encrypt_decrypt.dart`):**
  - Uses `package:encrypt/encrypt.dart` with **AES-CBC** and **PKCS7** padding (`encryptInputParams` / `decryptApiResponse`).
- **HTTP Interceptor (`lib/utility/api_service_interceptor.dart`):**
  - Configured with `Dio` (`ResponseType.plain`, 30s timeout) and `talker_flutter` logging.
  - Automatically decrypts responses on HTTP `200`, `227`, and `400`, parses `ApiBaseResponse` (`StatusCode` 210–214) for user alerts/snackbars, attaches `'authorization': jwtToken` on authenticated calls, and queues/retries concurrent `401`/`403` requests during re-authentication via `ApiController._handleUnauthorizedAndRetry`.

---

## Localization, Language Switching & Version Caching

### Two-Layer Localization

- **Static ARB fallback (`lib/l10n/app_en.arb`):** `AppLocalizations.supportedLocales = [Locale('en')]`, `fallbackLocale: Locale('en')`.
- **Flutter `Locale` (`lib/controller/language_controller.dart`):**
  - On `onInit()`, `loadLanguage()` reads `"app_language"` from `SharedPreferences` (default `"en"`).
  - `setLanguage(code)` persists the code to `SharedPreferences` and calls `Get.updateLocale(Locale(code))`.
- **Dynamic API-driven labels (`lib/localization/dynamic_app_localizations.dart` & `lib/controller/dynamic_locale_controller.dart`):**
  - `DynamicLocaleController.trApi(key, params)` resolves UI strings from `labels` (with `${param}` interpolation) and falls back to `key` if not found.

### Language Selection & Change Flow (`ApiController`)

1. **Initial language selection (`lib/view/language/language_selection_view_controller.dart`):**
   - Fetches languages via `apiController.fetchLanguageList()` (`GET common/language`) and highlights the saved `LanguageController.locale` language code.
   - On submit: updates `LanguageController.setLanguage(code)`, saves `languageId` in `LocalDB().setLanguageId(languageId)` and `homeController.selectedLanguageId`, calls `apiController.getLanguageLabels(languageId)`, and sets `LocalDB().setIsLanguageSelected(true)`.
2. **Changing language in Settings (`lib/view/settings/preferred_language_settings_view_controller.dart` → `ApiController.changeLanguage`):**
   - Calls `POST users/changelanguage` with `{ user_id, language_id }`.
   - On `StatusCode == 209`:
     1. Updates `homeController.selectedLanguageId` and `LocalDB().setLanguageId(languageId)`.
     2. Calls `clearVersionList()` to clear cached versions and dashboard/slider caches in `LocalDB`.
     3. Calls `fetchVersionsList(isUserLoggedIn: true, jwtToken: ..., isFromPushti: true, isForcedUpdate: true)`.
     4. Calls `getLanguageLabels(languageId)` to download and cache the new language's labels.

### Version Checking & Caching (`ApiController.fetchVersionsList`)

`fetchVersionsList(...)` calls `GET common/versions` (when online) and compares each server timestamp (`DateTime.parse(versionString)`) against the stored timestamp in `LocalDB` (`SharedPreferences`), refreshing only when the stored version is empty, invalid, or older (`apiDate.isAfter(localDate)`):

| Resource              | Version Key (`common/versions`) | `LocalDB` Version Key                                     | `LocalDB` Cache Key                                             | Refresh Call                                          |
| :-------------------- | :------------------------------ | :-------------------------------------------------------- | :-------------------------------------------------------------- | :---------------------------------------------------- |
| **UI Labels**         | `@@labels_version@@`            | `getLabelLanguageVersion` / `setLabelLanguageVersion`     | `getLanguageLabelsCache` / `setLanguageLabelsCache`             | `getLanguageLabels(languageId)` (`GET common/labels`) |
| **Dashboard HTML**    | `@@dashboard_version@@`         | `getDashboardVersion` / `setDashboardVersion`             | `getDashboardHtmlCache` / `setDashboardHtmlCache`               | `fetchDashboardHtmlContentApi(...)`                   |
| **Dashboard Sliders** | `@@dashboard_slider_version@@`  | `getDashboardSliderVersion` / `setDashboardSliderVersion` | `getDashboardImageSliderCache` / `setDashboardImageSliderCache` | `fetchDashboardImageSliderApi(...)`                   |
| **Pushti Practices**  | `@@pushti_practices_version@@`  | `getPushtiPracticesVersion` / `setPushtiPracticesVersion` | `setPushtiPracticesCache`                                       | `pushtiPracticesApi(...)`                             |

- **Cache-first label loading (`ApiController.getLanguageLabels`):** Immediately loads any cached JSON from `LocalDB().getLanguageLabelsCache()` into `DynamicLocaleController.setLabels(..., isFromCache: true)`, then fetches fresh labels from `GET common/labels`, caches them in `LocalDB`, and updates `@@labels_version@@`.

---

## Assets, Theme & UI Widgets

- **Theme (`lib/const/theme.dart`):** `Themes.lightTheme` with `google_fonts`.
- **Assets (`pubspec.yaml`):**
  - Icons & Images: `assets/icons/otp-code.png`, `assets/images/app_logo.png`, `toran.png`, `pray.png`, `daily_pranali_header.png`, `seva_pranalika.png`
  - Lottie Animations (`assets/lottie/`): `lock.json`, `exception.json`, `success.json`, `exclamation.json`, `alert.json`, `close.json`, `email_not_verified.json`, `email_verified.json`, `audio_visualizer.json`, `NoInternet.json`
- **Launcher Icons (`flutter_launcher_icons`):** Configured for Android & iOS from `assets/images/app_logo.png` (`#ffffff` adaptive background). Run:
  ```bash
  dart run flutter_launcher_icons
  ```

---

## Platform Configuration (Android & iOS)

- **Android (`android/app/build.gradle.kts`, `android/app/src/main/AndroidManifest.xml`):**
  - Application ID / Namespace: `com.vyo.pushtimarg`
  - App Label: `VYO World`
  - Java/Kotlin toolchain: Java 17 (`JavaVersion.VERSION_17`, `jvmToolchain(17)`)
  - Release signing: configured via `android/key.properties` (`android/app/vyo-pushtimarg.jks`)
  - Permissions & queries: `INTERNET`, `usesCleartextTraffic="true"`, URL/intent queries for `PROCESS_TEXT`, `mailto`, `sms`, `tel`, `https`, `CustomTabsService`.
- **iOS (`ios/Runner/Info.plist`, `ios/Runner.xcodeproj/project.pbxproj`):**
  - Bundle ID: `com.vyo.pushtimarg`
  - Deployment target: iOS `13.0`
  - Display Name: `VYO World`
  - Portrait-only (`UIInterfaceOrientationPortrait`), `NSAllowsArbitraryLoads = true`, `NSAllowsPictureInPictureMediaPlayback = true`, `LSApplicationQueriesSchemes` (`sms`, `tel`, `mailto`, `https`, `http`).
- **Firebase:** No Firebase SDK dependencies or `google-services.json` / `GoogleService-Info.plist` files are currently configured.

---

## Linting & Testing

- **Static Analysis (`analysis_options.yaml`):** Uses `package:flutter_lints/flutter.yaml`.
  ```bash
  flutter analyze
  ```
- **Tests (`test/widget_test.dart`):** Currently contains only the default placeholder smoke test.
  ```bash
  flutter test
  ```
