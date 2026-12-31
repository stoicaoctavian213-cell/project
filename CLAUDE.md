# Project Rules & Design System (Siri AI & Dynamic Island)

## 1. Tech Stack & Architecture
- Language: Kotlin, UI: Jetpack Compose (Material 3 as base, custom iOS-like components).
- Build System: Gradle (Kotlin DSL), target Android 13+ (API 33+) with backward compatibility down to API 26.
- Overlays: WindowManager (`TYPE_APPLICATION_OVERLAY`) and `AccessibilityService` (`TYPE_ACCESSIBILITY_OVERLAY`) for lockscreen and system-wide display.
- Live Activities Data: `MediaSessionManager`, `TelecomManager`, `NotificationListenerService`, `AudioManager`, and `BroadcastReceiver` (battery, Bluetooth, ringer mode, flashlight).
- Shaders: AGSL (`RuntimeShader` on Android 13+) for Siri AI rainbow edge glow and Liquid Glass refraction, with graceful fallback on older APIs.

## 2. Strict Visual & Anti-Slop Rules
- **NO EMOJIS:** Never use Unicode emojis (e.g. 🚀, ✨, 🎵, 🤖, ⚙️, 📞) anywhere in UI text, buttons, titles, notifications, logs, or comments.
- **Vector Icons Only:** Use clean vector icons (`Icons.Rounded.*` or custom `ImageVector` / XML drawables) styled strictly like Apple SF Symbols.
- **True iOS Dynamic Island Aesthetics:**
  - Always inspect images in `/design_refs` (if present) before building or modifying UI components to match exact proportions, corner radii, padding, and typography.
  - Dynamic Island must use pure OLED black (`#000000`) with a subtle `0.5.dp` border (`Color.White.copy(alpha = 0.12f)`).
  - Support compact, minimal, split (two capsules with liquid-drop metaball merge via `RenderEffect`), and expanded card states.
  - Liquid Glass panels must use subtle blur, translucency, and clean sans-serif typography without heavy drop shadows or bright Material purple/pink defaults.
- **Physics & Animations:** Always use damped `spring()` animations (`dampingRatio` around 0.72–0.8f, `stiffness` ~380–450f) instead of linear or abrupt transitions.

## 3. Coding, Build & Git Discipline
- Never replace existing code with placeholders like `// TODO` or `// rest of code unchanged`. Always write complete, compilable files.
- Keep foreground/overlay services lightweight, battery-friendly, and resilient against HyperOS/MIUI background killing.
- Ensure `.github/workflows/build.yml` is configured to automatically build `assembleDebug` APK and upload it as a GitHub Actions artifact on every push.
- Before finishing any task, double-check all imports, Gradle dependencies, and Kotlin types so GitHub Actions builds cleanly without errors.
