---
name: android-remote-ui
description: Implement dynamic UI updates, A/B screen variations, and modular data-driven architectures in Android (Kotlin/Jetpack Compose) using Remote Config and Server-Driven UI ("Lego Brick" components) without requiring a new APK build. Use when building feature-flagged screens, remote UI switchers, or JSON-driven Compose layouts.
---

# Android Dynamic UI & Remote Config Architecture

## Core Constraints & Google Play Compliance
- **No Dynamic Code Execution:** Never generate code that downloads or executes `.dex`, `.jar`, or raw bytecode at runtime. All Kotlin/Compose code must be compiled into the APK at build time.
- **Data-Driven Runtime Control:** Only fetch configuration data (strings, booleans, JSON payloads) at runtime via Remote Config (Firebase Remote Config, Statsig, GrowthBook, or a custom REST/JSON endpoint).
- **Offline-First Defaults:** Always bundle safe, working fallback defaults in Kotlin so the app renders immediately without network access or crashes.

---

## Pattern 1: Pre-Built Screen Variations + Remote Config
Use this when switching between distinct, pre-compiled screen designs (e.g., `PlaylistScreenV1`, `PlaylistScreenV2`).

### Implementation Steps
1. **Define Variant Keys & Sealed State:**
   Create a type-safe representation of all compiled UI variants with a guaranteed fallback.
   ```kotlin
   enum class ScreenVariant(val key: String) {
       V1_DEFAULT("v1_default"),
       V2_SEARCH("v2_with_search"),
       V3_COMPACT("v3_compact");

       companion object {
           fun fromKey(key: String?): ScreenVariant =
               entries.find { it.key == key } ?: V1_DEFAULT
       }
   }
   ```
2. **Build Isolated Composables:**
   Keep each variation in its own `@Composable` function (`PlaylistScreenV1`, `PlaylistScreenV2`) sharing the same ViewModel/UI state contract so switching variants doesn't duplicate business logic.
3. **Wire the Remote Switcher:**
   Read the active variant string from Remote Config (with local default) and route via a `when` block:
   ```kotlin
   @Composable
   fun PlaylistScreenRouter(variant: ScreenVariant, uiState: PlaylistUiState) {
       when (variant) {
           ScreenVariant.V1_DEFAULT -> PlaylistScreenV1(uiState)
           ScreenVariant.V2_SEARCH -> PlaylistScreenV2(uiState)
           ScreenVariant.V3_COMPACT -> PlaylistScreenV3(uiState)
       }
   }
   ```

---

## Pattern 2: The "Lego Brick" Approach (Server-Driven UI)
Use this when screens, menus, or feed layouts need to be reordered, added, or removed dynamically from a backend JSON payload without writing new screen wrappers.

### Implementation Steps
1. **Define Polymorphic UI Bricks (`kotlinx.serialization`):**
   Model each reusable UI component as a `@Serializable` subclass of a `sealed interface`. Configure `Json { ignoreUnknownKeys = true }` so older app versions safely ignore newer server components.
   ```kotlin
   @Serializable
   sealed interface UiBrick {
       @Serializable
       @SerialName("search_bar")
       data class SearchBar(val placeholder: String) : UiBrick

       @Serializable
       @SerialName("playlist_header")
       data class PlaylistHeader(val title: String, val subtitle: String? = null) : UiBrick

       @Serializable
       @SerialName("track_row")
       data class TrackRow(val id: String, val title: String, val artist: String) : UiBrick
   }
   ```
2. **Create the Component Registry in Jetpack Compose:**
   Map each `UiBrick` subclass to a small, stateless `@Composable` brick inside a `LazyColumn`:
   ```kotlin
   @Composable
   fun DynamicBrickScreen(bricks: List<UiBrick>, onAction: (String) -> Unit) {
       LazyColumn {
           items(bricks) { brick ->
               when (brick) {
                   is UiBrick.SearchBar -> SearchBarBrick(brick.placeholder, onAction)
                   is UiBrick.PlaylistHeader -> HeaderBrick(brick.title, brick.subtitle)
                   is UiBrick.TrackRow -> TrackRowBrick(brick, onAction)
               }
           }
       }
   }
   ```
3. **Keep Parsers/Extractors Data-Driven (Optional):**
   If pairing with a modular `:extractor` Gradle module, pass remote JSON config (base URLs, endpoints, JSON field keys, or `v1`/`v2` extractor flags) into the extractor at runtime instead of hardcoding strings.

---

## Output Checklist When Generating Code
- Include `kotlinx.serialization` annotations with explicit `@SerialName` tags.
- Ensure `ignoreUnknownKeys = true` is set on the `Json` parser for backward compatibility.
- Provide local default values for every remote flag or config model.
- Keep UI components stateless and separated from Remote Config SDK calls (expose flags via a Repository or ViewModel `StateFlow`).
