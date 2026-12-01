ANDROID CODE STUDIO - APP-WIDE UI REDESIGN UPDATE

This update applies a shared visual system across the AndroidIDE app theme and the main feature layouts.

DESIGN SYSTEM
- Midnight navy / surface-based dark theme with cyan primary and violet secondary accents.
- Matching light theme palette.
- Shared Material 3 button, card, text-input and chip styles.
- Consistent rounded corners, subtle outlines and low-elevation surfaces.
- Status/navigation bars follow the active theme.
- Reusable panel and input backgrounds.

UPDATED AREAS
- Global app theme and component defaults (affects screens that use Material components).
- Main/home shell and home dashboard surface.
- AI Agent, AI history/preferences/chat surfaces.
- Git client, branches, changes, history, remotes and logs.
- File browser and project/template screens.
- Terminal and build variants.
- Settings, preferences, contributors, review changes.
- Git clone/project list and project/file dialogs.

FUNCTIONALITY
No Kotlin/Java business logic, IDs, click listeners, navigation destinations, editor engine, terminal engine or build logic was intentionally changed. The update is resource/layout styling only.

VALIDATION
- XML well-formedness checked for the modified resource files: passed.
- Gradle resource/build task could not run because the Gradle wrapper distribution (Gradle 9.8.2) was not available locally and the environment could not reach services.gradle.org. Build status is therefore NOT verified.

INSTALLATION
Option A (recommended): replace your repository/project with the complete ZIP contents, keeping the project root folder structure.
Option B: extract the patch ZIP into the existing project root and choose overwrite/replace for matching files. Do not put the patch ZIP inside an extra nested folder.

After replacing files, sync/build the project in AndroidIDE or GitHub Actions. If aapt/Gradle reports an error, share the complete first error block and the affected file path.
