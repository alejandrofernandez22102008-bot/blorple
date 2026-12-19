# AURA OCR porting status

Branch: `aura/ocr-v2-integration`

## Scope

Add an offline, CPU-first OCR backend while preserving the existing Android PDF renderer and Flutter method-channel contract until the Dart callers are migrated deliberately.

## Verified repository baseline

- Android application module: `android/app`.
- Android Gradle Plugin: 8.9.1.
- Kotlin Android plugin: 2.1.0.
- Gradle wrapper: 8.12.
- Existing PDF renderer: `PdfPageRenderer.kt`, based on Android `PdfRenderer`.
- Existing OCR channel: `pocketllm_lite/ocr`.
- Existing OCR method: `recognizeText`, taking an image path and returning `text` and nullable `confidence`.
- Current OCR backend: Google ML Kit Latin text recognition 16.0.1.
- Flutter dependencies already include `crypto`, `archive`, `file_picker`, `path_provider`, and PDF support.
- No LiteRT classic or OpenCV dependency is currently declared in `android/app/build.gradle.kts`.

## Changes made in this branch

- `PdfPageRenderer.renderPage` now recycles its bitmap in a `finally` block, including when rendering or PNG encoding fails.
- PNG encoding failure now raises an explicit error rather than returning a potentially invalid file path.

## Integration plan

1. Preserve the existing PDF renderer and channel name.
2. Introduce a native OCR engine behind a small interface; keep ML Kit available until the replacement passes tests.
3. Start CPU-only. Load one recognizer bucket at a time and release it when switching buckets.
4. Keep model files in app-private storage. Do not accept model-provided hashes as trusted values.
5. Block model import in release builds until model provenance, redistribution terms, and trusted SHA-256 digests are independently verified and pinned in native code.
6. Add explicit cancellation, serialized execution, bounded image dimensions, temporary-file cleanup, and deterministic native resource release.
7. Add tests for invalid inputs, corrupted models, cancellation, low-memory behavior, PDF pages, and OCR output.
8. Only then add LiteRT/OpenCV dependencies and enable the new backend by default.

## Open verification items

- The earlier local OCR prototype archive is not available in the current working runtime; this document records the verified repository baseline rather than claiming that prototype code has been restored.
- PP-OCRv6 model tensor shapes, preprocessing, output semantics, character dictionary, licenses, and official hashes remain unverified.
- LiteRT classic 1.4.2 and OpenCV 5.1.0 are candidates only; compatibility, ABI packaging, APK size, and native-library collisions have not been tested.
- No Android build or Redmi A3x runtime test has yet validated the OCR port.

## Safety against premature activation

Do not remove ML Kit, package model weights, enable model import, or claim PP-OCRv6 support until the verification items above are closed.