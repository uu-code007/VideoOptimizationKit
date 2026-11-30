# VideoOptimizationKit

[简体中文](README.md)

VideoOptimizationKit is an on-device video enhancement SDK for editors, camera apps, and user-generated content tools. A shared JSON recipe describes the operation order for iOS and Android file export.

**[Download the Android demo APK](demo/android/VideoOptimizationKit-Android-Demo-0.1.0.apk?raw=1)** · [Installation and walkthrough](demo/android/README.md) · [SHA-256](demo/android/VideoOptimizationKit-Android-Demo-0.1.0.apk.sha256)

The app includes five effects and local sample clips. Select an effect or import your own video, compare the original and processed output, and save the MP4 on your device. Requires Android 9+, arm64-v8a, and OpenGL ES 3.1.

| Operation | Use case |
| --- | --- |
| Deflicker | Reduce periodic exposure flicker in footage recorded under artificial light |
| Stabilization | Smooth handheld camera movement with cropping and resampling |
| Temporal denoise | Reduce low-light noise while limiting motion trails |
| Adaptive color | Adjust brightness, contrast, and saturation to the input |
| 2× interpolation | Generate intermediate frames, for example 30 fps to 60 fps |
| 2× super-resolution | Upscale both dimensions and enhance detail within the device's encoding limits |
| Adaptive sharpening | Sharpen local detail while limiting overshoot |

iOS uses a Metal XCFramework for iOS 15 and later. Android uses an arm64-v8a AAR for API 28 and later with OpenGL ES 3.1. SDK binaries use signed offline licenses scoped to each app, an expiration date, and the requested operations.

- [Integration snippets for iOS and Android](docs/QUICKSTART.md)
- [Example editing recipes](examples/)
- [Device and export measurements](docs/PERFORMANCE.md)
- [Synthetic exposure flicker side-by-side demo](media/deflicker-comparison.mp4)

For an evaluation build, SDK pricing, or a commercial source license, send the platform, app identifier, representative input specs, and required operations to the [contact listed in the main README](README.md#评估与源码授权).
