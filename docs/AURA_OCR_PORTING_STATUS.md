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

## Source audit update — OneBox reference implementation

Reference inspected at OneBox commit `e86d2fea4557023ff9b96745dfa235762711d3a5`:

- The FOSS engine source is explicitly Apache-2.0 licensed.
- Its FOSS implementation imports the classic TensorFlow Lite Interpreter API (`org.tensorflow.lite.Interpreter`), not the newer LiteRT CompiledModel API. The module declares the classic LiteRT 1.4.2 dependency line for that flavor.
- OpenCV is pinned to 5.1.0 in that upstream version catalog.
- The OCR pipeline uses a 640×640 detector, recognition height 48, and 320/640/960 width buckets; it also contains optional orientation correction.
- The upstream model-store implementation downloads a ZIP and accepts a nullable checksum from remote configuration. AURA will not copy that trust model: AURA requires a pinned, non-null trusted digest before installation, with no remote override.
- The upstream repository README currently describes the OCR runtime as ONNX Runtime in one section, while the inspected FOSS engine source imports TensorFlow Lite. Treat the executable source and module dependency declarations as authoritative for this audited variant; verify the exact upstream commit and artifact before porting.

## Revised implementation decision

Use the classic TensorFlow Lite Interpreter-compatible runtime as the first candidate for a CPU-only port, rather than LiteRT 2.x CompiledModel. This is a candidate decision, not a validated dependency integration. Confirm artifact coordinates, minimum Android API, ABI/native packaging, and compatibility with this project's AGP 8.9.1 / Kotlin 2.1.0 before adding dependencies.

The upstream OCR engine and helpers are Apache-2.0 source files and may be adapted subject to retaining required notices and marking modified files. This does not establish the license or redistribution rights for the model weights or character dictionary. Those remain blocked pending independent provenance and licensing evidence.

No upstream OCR source has been copied into this branch yet. No runtime dependency has been added, and no build or device test has been performed.


## Implementation-source verification correction

The upstream files were fetched directly at commit `e86d2fea4557023ff9b96745dfa235762711d3a5`. The exact FOSS source set is:

- `feature/on-device-ocr/src/foss/java/com/wanbaohe/ocr/data/PpOcrV6Engine.kt`
- `feature/on-device-ocr/src/main/java/com/wanbaohe/ocr/data/DetectionDecoder.kt`
- `feature/on-device-ocr/src/main/java/com/wanbaohe/ocr/data/TextLineCropper.kt`
- `feature/on-device-ocr/src/main/java/com/wanbaohe/ocr/domain/PpOcrSpec.kt`
- `feature/on-device-ocr/src/main/java/com/wanbaohe/ocr/data/OcrModelStore.kt`

The inspected FOSS engine explicitly imports `org.tensorflow.lite.Interpreter` and `org.tensorflow.lite.gpu.GpuDelegate`; its module declares classic LiteRT 1.4.2 and OpenCV 5.1.0. Its model holder uses direct ByteBuffers for fixed tensor I/O. The engine attempts a GPU delegate before CPU fallback. AURA must deliberately omit the GPU delegate and use CPU-only execution.

The upstream README contains a broader statement that PP-OCRv6 uses ONNX Runtime + OpenCV. That conflicts with the inspected FOSS source and its FOSS dependency declarations. Therefore, do not generalize the README statement to this FOSS variant: the audited FOSS implementation is the classic TensorFlow Lite Interpreter path. Other build flavors may use a different runtime.

The upstream `OcrModelStore` is unsuitable as-is: it accepts a nullable checksum from remote configuration, allows a configurable URL/pack ID, and follows HTTP redirects. AURA will not port those trust decisions. The upstream engine is also more complex than the first AURA milestone; port only after extracting a minimal CPU-only path and validating tensor shapes against the actual licensed model artifacts.

## Next technical gate

Before adding code or dependencies, verify:
- the actual TFLite model files and their tensor input/output shapes;
- model and dictionary redistribution licenses and provenance;
- pinned SHA-256 values from a trusted source;
- the exact Maven coordinates and transitive native ABIs for LiteRT classic 1.4.2 and OpenCV 5.1.0;
- whether the app's current minSdk and packaging settings support those artifacts.

Until these are verified, retain ML Kit and do not claim PP-OCRv6 is operational.


## Model-artifact audit update — independent PP-OCRv6 LiteRT publication

An independent public artifact repository was located: `litert-community/PP-OCRv6-Small-LiteRT`, Hugging Face commit `ce3822e060428a902434ca0ee7322fbbeaf2180d`. Its model card declares Apache-2.0 and identifies the upstream base models as `PaddlePaddle/PP-OCRv6_small_det_safetensors` and `PaddlePaddle/PP-OCRv6_small_rec_safetensors`. Its provenance/evaluation records pin the upstream detector and recognizer revisions and describe conversion through LiteRT Torch. Treat this as a separate candidate artifact source; do not assume it is byte-identical to the ZIP hosted by OneBox.

### Published tensor contract and SHA-256

| File | Input FP32 NCHW | Output FP32 | SHA-256 |
|---|---|---|---|
| `ppocrv6_small_det_640_fp32.tflite` | [1,3,640,640] | [1,1,640,640] | `ec9430b6e592ffb28e83b6bab539262a30d267d2475c136b193926ad83835768` |
| `ppocrv6_small_rec_320_fp32.tflite` | [1,3,48,320] | [1,40,18710] | `569bae77214a57476106ae66996f4ba4ef3ac66f81d150966c44e31a8fb0ae36` |
| `ppocrv6_small_rec_640_fp32.tflite` | [1,3,48,640] | [1,80,18710] | `904c9a589763123d8a4c01d205c78669cfe3723b2a23b2221bdeb26fccc66a5d` |
| `ppocrv6_small_rec_960_fp32.tflite` | [1,3,48,960] | [1,120,18710] | `cc72f0f41729e0e5d66194ff657d25cdd10646a2066a780e01b13357135e553e` |
| `characters.json` | — | 18,710-token CTC vocabulary | `9c89db8aa95ad30c83ee305d53d366c6bba3f85ff2eab0375ef345fd50b0674a` |

The published model sizes are 12,380,664 bytes for the detector and 21,477,068 / 21,477,068 / 21,476,976 bytes for the three recognizers; the dictionary is about 169 KB. Outputs are already probabilities. The dictionary's blank token is index 0 and its final token is a space.

### Compatibility and quality caveats

- The independent Android example uses LiteRT 2.2.0 CompiledModel and validates explicit FP32 GPU execution on one Samsung S26 configuration. This does not validate the Redmi A3x or AURA's intended CPU-only Android runtime.
- Its CPU parity/evaluation includes host CPU tests; do not interpret that as a completed Android CPU device test.
- The OneBox FOSS variant at the audited commit uses classic Interpreter 1.4.x, not CompiledModel 2.2.0. Compatibility of these exact published files with Interpreter 1.4.x remains untested.
- The independent publication reports synthetic-fixture parity, but explicitly says the source task-quality acceptance gate was not met and that the fixtures are not a broad real-world accuracy benchmark.
- Its preprocessing contract includes an exact uint8 bilinear resize implementation. It reports that ordinary OpenCV resize differs by a pixel value on tested crops. OneBox's inspected engine uses OpenCV resize; do not assume the two pipelines are numerically interchangeable.
- OneBox's hosted ZIP URL is documented in source, but no extracted-file hash comparison has been performed against the independent repository. The ZIP's identity, exact contents, and redistribution terms therefore remain unverified.

### Gate status

The independent repository provides a plausible, separately licensed source with pinned digests and tensor metadata. It is now the preferred candidate for artifact-level verification, but it does **not** close AURA's integration gate. Before activation, verify the actual downloaded bytes against these hashes, review the complete upstream provenance and notices, confirm runtime/operator compatibility for the chosen CPU interpreter, and run the project's own OCR tests. Keep ML Kit enabled and model import disabled until then.

References:
- https://huggingface.co/litert-community/PP-OCRv6-Small-LiteRT
- https://huggingface.co/litert-community/PP-OCRv6-Small-LiteRT/commit/ce3822e060428a902434ca0ee7322fbbeaf2180d
- https://huggingface.co/litert-community/PP-OCRv6-Small-LiteRT/blob/main/INTEGRATION.md


## Runtime compatibility and artifact-verification update

The pinned Hugging Face integration document was inspected at commit `ce3822e060428a902434ca0ee7322fbbeaf2180d`.

- The published Android example uses `com.google.ai.edge.litert:litert:2.2.0` and the `CompiledModel` API. Its documented test app used minSdk 26, compileSdk 35, Java/JVM 17 and arm64-v8a. The example explicitly selects GPU FP32; it is not an Android CPU-only recipe.
- The same document includes CPU execution examples using LiteRT CompiledModel on a host, and reports CPU parity. That does not establish CPU runtime performance or compatibility on the Redmi A3x.
- Google's current Android support table identifies LiteRT 2.2.0 as CompiledModel-capable with minSdk 23, and classic Interpreter 1.4.2 with minSdk 21. Google's current guide recommends CompiledModel for modern development and retains Interpreter for backward compatibility. AURA's effective minSdk is inherited from Flutter and has not yet been resolved from a CI build.
- AURA's current Android module uses AGP 8.9.1, Kotlin Android plugin 2.1.0 and Java/Kotlin JVM target 8. These differ from the published example's Kotlin 2.2.10 / JVM 17 setup. Dependency resolution, bytecode compatibility, native ABI packaging and runtime API compatibility must be tested in CI before selection.
- LiteRT 2.2.0 is the model publisher's documented Android integration version, while Google's newer Android guide now lists 2.4.1 as current. Do not silently upgrade the example to 2.4.1: first compile a minimal compatibility probe against the actual AURA toolchain and verify the model operators on CPU.

### Important limitation: hashes are published, not yet recomputed locally

The five SHA-256 values and tensor dimensions currently recorded above come from the pinned Hugging Face source code and integration documentation. The binary model files could not be downloaded into the current working environment, so AURA has **not** independently recomputed their SHA-256 values or inspected the FlatBuffer tensors from the actual bytes. Treat them as publisher-declared trusted-candidate digests, not locally verified artifacts. No model file has been committed to the repository.

The model card and third-party notices declare Apache-2.0 for the converted graphs and trace the source weights to pinned PaddlePaddle model revisions, also declared Apache-2.0. Preserve the model/runtime notices and the PyTorch BSD-3-Clause notice for the resize helper if adapted. This provenance is documented by the publisher; AURA has not independently reproduced the conversion.

### Current decision

- Keep model import disabled and ML Kit intact.
- Do not port OneBox's OpenCV preprocessing as-is: the independent release requires a specific byte-exact uint8 bilinear resize, and reports that ordinary OpenCV resize is not interchangeable.
- Prefer a small CPU-only CompiledModel compatibility prototype over the classic Interpreter 1.4.x path, but only after checking actual model files and compiling against AURA's toolchain.
- Next gate: obtain the exact pinned binary artifacts in a build environment, verify all SHA-256 digests and tensor metadata from bytes, then build a minimal CPU-only Android instrumentation test. No production OCR integration is authorized by this audit alone.

References:
- https://huggingface.co/litert-community/PP-OCRv6-Small-LiteRT/blob/ce3822e060428a902434ca0ee7322fbbeaf2180d/INTEGRATION.md
- https://huggingface.co/litert-community/PP-OCRv6-Small-LiteRT/blob/ce3822e060428a902434ca0ee7322fbbeaf2180d/THIRD_PARTY_NOTICES.md
- https://developers.google.com/edge/litert/android


## Reproducible artifact and host-CPU verification workflow

Added `.github/workflows/ppocrv6-cpu-verification.yml` on the feature branch. It is manually triggered only and:
1. Downloads the Hugging Face repository at immutable revision `ce3822e060428a902434ca0ee7322fbbeaf2180d`.
2. Recomputes SHA-256 for the four FP32 TFLite files and `characters.json`, and checks published byte sizes where pinned.
3. Checks that the vocabulary JSON contains 18,710 entries.
4. Installs the publisher's locked Python requirements and runs the complete supplied OCR fixture pipeline using explicit host CPU inference.

This workflow is a reproducible **host CPU/artifact gate**, not an Android build or Redmi A3x test. It has been committed but has not yet been dispatched; no pass/fail result exists. The workflow does not copy model files into AURA, does not enable model import, and does not alter ML Kit.

Commit: `ab4f0bbcabb86a68dbfb8b1567800a8762887c1f`.

Next gate after the workflow passes: build a minimal Android CPU-only CompiledModel probe against the actual AURA Gradle/AGP/Kotlin toolchain, then test on a physical Android device. Do not infer device performance from the host CPU run.


### Workflow trigger status

The verification workflow now supports both manual dispatch and pushes to `aura/ocr-v2-integration`. GitHub currently reports no workflow runs for the latest commit, so the artifact download, SHA-256 checks and host CPU inference remain **not executed**. No Android/device test has been run.
