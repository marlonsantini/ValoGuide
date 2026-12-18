# ValoGuide

An unofficial Valorant guide for Android. Browse agents and their abilities, maps and weapons. The interface is available in 16 languages, and the data comes from the community API [valorant-api.com](https://valorant-api.com).

**Status:** not currently available on Google Play. The source code is the reference for how the app works today.

## From Views to Compose

The app was first built with Fragments and XML layouts, then moved to Jetpack Compose in August 2026. The [migration commit](https://github.com/marlonsantini/ValoGuide/commit/e2cc9ef98581e691d807950aa2a651a2a6bc2e41) replaced every Fragment and RecyclerView adapter with composables, and switched the ViewModels from `LiveData` to `StateFlow`. The repositories and the Retrofit service were not touched.

- **Screens:** Fragments with XML layouts and ViewBinding → composables in [`ui/screens`](app/src/main/java/fingerfire/com/valoguide/ui/screens).
- **Lists:** RecyclerView adapters → `HorizontalPager`, `LazyColumn` and `LazyRow`.
- **Navigation:** Navigation component with XML graphs → Navigation Compose with a bottom `NavigationBar` ([`MainActivity.kt`](app/src/main/java/fingerfire/com/valoguide/MainActivity.kt)).
- **State:** `LiveData` → `StateFlow`, collected with `collectAsStateWithLifecycle()`.
- **Kept:** MVVM, Koin, the repositories, Retrofit and Moshi.

[COMPOSE_MIGRATION.md](COMPOSE_MIGRATION.md) lists what changed and what is left over from the Views stage.

## How state works

Each screen has one ViewModel that exposes a single immutable view state as a `StateFlow`. The screen collects it with `collectAsStateWithLifecycle()` and draws one of three cases: loading (no data yet), content, or an error message when the ViewModel has marked the request as failed.

The agent filter shows the pattern end to end:

1. The screen renders one chip per role. Tapping a chip calls `onRoleSelected(role)`.
2. [`AgentViewModel`](app/src/main/java/fingerfire/com/valoguide/features/agents/ui/AgentViewModel.kt) stores the role in the state. Tap the selected role again to clear the filter.
3. [`AgentViewState`](app/src/main/java/fingerfire/com/valoguide/features/agents/ui/viewstate/AgentViewState.kt) keeps the full list and the selected role, and derives `filteredAgents` from them. The original list remains unchanged. The visible agents are derived from the selected role, so clearing the filter requires no additional network request.

The weapons screen follows the same idea for its search field: the full list stays in the state, and `filteredWeapons` is derived from the search text, so typing or clearing the search does not trigger a network request ([`WeaponViewModel`](app/src/main/java/fingerfire/com/valoguide/features/weapons/ui/WeaponViewModel.kt), [`WeaponViewState`](app/src/main/java/fingerfire/com/valoguide/features/weapons/ui/viewstate/WeaponViewState.kt)).

## Architecture

A single `:app` module organised by feature. Each feature has a data layer (repository and API responses), a Koin module and its ViewModels. There is no separate domain layer: the ViewModels call the repositories directly.

The source code is in [`app/src/main/java/fingerfire/com/valoguide`](app/src/main/java/fingerfire/com/valoguide):

```
valoguide/
├── api/
├── network/
├── di/
├── extensions/
├── features/
│   ├── agents/
│   │   ├── data/
│   │   ├── di/
│   │   └── ui/
│   ├── maps/
│   └── weapons/
└── ui/
    ├── screens/
    ├── components/
    └── theme/
```

- `api/`: `ValorantApi`, the Retrofit service for valorant-api.com.
- `network/`: Retrofit and OkHttp setup.
- `di/`: app-wide Koin modules.
- `extensions/`: language selection, plus older View helpers.
- `features/`: one package per feature (agents, maps, weapons), each with the same three parts:
  - `data/`: the repository and the API response models;
  - `di/`: the feature's Koin module;
  - `ui/`: the ViewModels and their view states.
- `ui/screens/`: the list and detail composables for each feature.
- `ui/components/`: shared composables, such as loading, error and titles.
- `ui/theme/`: Material 3 colours, typography and theme.

The request path for a screen is: composable → ViewModel ([`viewModelScope`](app/src/main/java/fingerfire/com/valoguide/features/agents/ui/AgentViewModel.kt)) → repository ([`AgentsRepository`](app/src/main/java/fingerfire/com/valoguide/features/agents/data/repository/AgentsRepository.kt)) → [`ValorantApi`](app/src/main/java/fingerfire/com/valoguide/api/ValorantApi.kt). The repository adds the request language, which [`getAppLanguage()`](app/src/main/java/fingerfire/com/valoguide/extensions/LanguageLocaleExtensions.kt) maps from the device locale to one the API supports. Koin wires the graph in [`ValorantApplication`](app/src/main/java/fingerfire/com/valoguide/ValorantApplication.kt).

## Stack

| Area | Libraries |
| --- | --- |
| UI | Jetpack Compose (BOM 2023.10.01), Material 3, Navigation Compose |
| State and async | AndroidX ViewModel, `StateFlow`, Kotlin coroutines |
| Network | Retrofit, OkHttp, Moshi |
| Dependency injection | Koin |
| Images | Coil |
| Other | Firebase Crashlytics and Analytics, Google Mobile Ads SDK |
| Build | Gradle 8.13, Android Gradle Plugin 8.13, Kotlin 1.9.22, Java 17 |
| Platform | minSdk 26, targetSdk 36 |

## Running locally

1. Use a recent Android Studio with JDK 17.
2. Open the project and run the `app` configuration. The Valorant data API needs no key.

The build applies the Google Services and Crashlytics plugins, which read `app/google-services.json`.

## Tests

The project has only the template tests created with the project (`ExampleUnitTest` and `ExampleInstrumentedTest`). There are no tests for the ViewModels, repositories or screens yet.

## Legal

ValoGuide isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
