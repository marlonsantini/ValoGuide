# Compose migration notes

The UI moved from Views to Jetpack Compose in August 2026. Two commits did the work:

- [`72c69b3`](https://github.com/marlonsantini/ValoGuide/commit/72c69b3275f9f95045cef414e8267210203cd8b1) targets Android 16 (API 36) and enables Compose in the build.
- [`e2cc9ef`](https://github.com/marlonsantini/ValoGuide/commit/e2cc9ef98581e691d807950aa2a651a2a6bc2e41) migrates the screens.

## What changed

- `MainActivity` is now a `ComponentActivity` that hosts a Navigation Compose graph with a bottom `NavigationBar` for agents, maps and weapons. Each of the three has a list route and a detail route.
- Six Fragments and six RecyclerView adapters were removed and replaced by six screens in [`ui/screens`](app/src/main/java/fingerfire/com/valoguide/ui/screens).
- The ViewModels moved from `LiveData` to `StateFlow`. Screens collect state with `collectAsStateWithLifecycle()` and get their ViewModel from Koin with `koinViewModel()`.
- The role chips on the agents screen and the search field on the weapons screen already existed, but the filtering lived inside the RecyclerView adapters. It now lives in the view state (`filteredAgents` and `filteredWeapons`), derived from the full list, and the selected role or search text is part of the state.
- A Material 3 theme was added in [`ui/theme`](app/src/main/java/fingerfire/com/valoguide/ui/theme).

## What did not change

- The repositories, the Retrofit service (`ValorantApi`) and the response models.
- Koin as the dependency injection framework, with one module per feature.
- The 16 string resource languages.

## Left over from the Views stage

These are still in the repository but are no longer referenced by the Compose code. Removing them is a separate, code-level change.

- XML layouts in `res/layout` (14 files), navigation graphs in `res/navigation`, and the bottom menu in `res/menu`.
- The Safe Args Gradle plugin and these dependencies: `navigation-fragment-ktx`, `navigation-ui-ktx`, `lifecycle-livedata-ktx`, `constraintlayout`, `legacy-support-v4` and `circleindicator`.
- View helpers in `extensions/`: `initAdMob`, `showDialogValorant`, `isInternetAvailable` and `createGradientDrawable`.

## Not done yet

- There are no ViewModel, repository or Compose UI tests. The project has only the template tests.
- The Compose BOM (2023.10.01) and Kotlin (1.9.22) are older than the AndroidX libraries the app already uses.
