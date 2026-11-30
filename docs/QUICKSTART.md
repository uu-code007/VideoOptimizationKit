# SDK 授权接入

iOS XCFramework 和 Android AAR 使用离线签名授权。每份授权绑定平台、Bundle ID 或 applicationId、到期时间和可用算法。激活与导出都在本机完成。每次进程启动后激活一次，可通过重新激活加载续期授权。

## iOS

将 `StandaloneVideoKit.xcframework` 加入 Xcode 目标并选择 **Embed & Sign**。把签发的 `license.vkl` 加入应用资源。

```swift
import Foundation
import StandaloneVideoKit

func exportVideo(input: URL, output: URL, recipeURL: URL, licenseURL: URL) async throws -> VideoExportResult {
    try VideoKitLicense.activate(from: licenseURL)
    let recipe = try VideoEditRecipe.load(from: recipeURL)
    return try await VideoProcessor().export(input: input, output: output, recipe: recipe)
}
```

激活也支持 `VideoKitLicense.activate(_ token: String)`。可以捕获 `VideoKitLicenseError` 获取缺少授权、签名错误、应用不匹配、过期和算法未授权等原因。

## Android

将 `android/video-optimization.aar` 加入应用依赖。将 `license.vkl` 放在 `src/main/assets/`。在后台线程调用导出。

```kotlin
import android.content.Context
import com.standalonevideokit.VideoKitLicense
import com.standalonevideokit.VideoOptimizer
import java.io.File

fun exportVideo(context: Context, input: File, output: File, recipe: File): VideoOptimizer.Result {
    val token = context.assets.open("license.vkl").bufferedReader(Charsets.US_ASCII).use { it.readText() }
    VideoKitLicense.activate(context, token)
    return VideoOptimizer.optimize(input, output, recipe, null)
}
```

`VideoKitLicense.LicenseException.getReason()` 返回具体原因。授权错误会在导出前返回，导出收尾时再次检查时效和权限。

## 常见问题

- 开发版、灰度版和正式版使用不同应用标识时，应各自申请授权。
- 一个编辑脚本的每项算法都需要列在授权内。
- 续期时更换本地授权文件并重新激活。离线模式采用设备时钟，实时吊销和设备数量统计需要另设联网服务。
