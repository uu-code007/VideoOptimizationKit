# Android 视频处理体验

[下载已签名的 APK](VideoOptimizationKit-Android-Demo-0.1.0.apk?raw=1) · [SHA-256 校验](VideoOptimizationKit-Android-Demo-0.1.0.apk.sha256)

适用于 Android 9（API 28）及以上的 arm64-v8a 手机，设备需要支持 OpenGL ES 3.1 和相应的视频编解码规格。体验包为 0.1.0，内置本应用的离线授权，有效至 2029-01-01 00:00 UTC。

![OnePlus 9 体验版导出预览](screenshot.png)

## 体验流程

1. 在 Android 手机上下载并安装 APK。按系统提示确认安装。打开 **VideoKit 体验**。
2. 选择一个算法。App 会加载对应的内置样片，也可以用 **选择视频** 导入本机素材。
3. 点 **开始处理**。完成后切换 **原片** 和 **处理后**，在相同进度对比。点 **保存结果** 可按系统文件选择器将 MP4 保存到指定位置。

| 可体验算法 | 内置样片中可观察的变化 |
| --- | --- |
| 去频闪 | 周期性明暗变化 |
| 视频防抖 | 画面边缘位移、防抖裁切 |
| 时域降噪 | 暗部颗粒、运动边缘 |
| 2× 视频插帧 | 15 FPS 到 30 FPS，保持原视频时长 |
| 自适应锐化 | 稍软的文字与细线边缘 |

内置样片为程序生成的测试画面。视频在手机本地处理。导入和保存通过 Android 系统文件选择器进行。智能调色、2× 超分和跨平台集成可通过 [SDK 评估入口](../../README.md#评估与源码授权) 获取。

ADB 安装命令

```sh
adb install -r VideoOptimizationKit-Android-Demo-0.1.0.apk
```
