# VideoOptimizationKit

[English](README.en.md)

**在手机端把抖动、闪烁、噪点和低清素材处理成可导出的视频。**

On-device video enhancement SDK for iOS and Android, with composable editing recipes.

面向视频编辑器、拍摄 App 和 UGC 工具。一套 SDK 提供七项处理和本地文件导出，应用可按素材选择单项功能，也可用同一份 JSON 在 iOS 和 Android 上配置处理顺序。处理在设备上完成，适合需要保留用户素材在本机的产品。

[查看算法能力](#算法能力) · [接入指南](docs/QUICKSTART.md) · [咨询评估与源码授权](#评估与源码授权)

## 下载 Android 体验 Demo

**[直接下载体验 APK](demo/android/VideoOptimizationKit-Android-Demo-0.1.0.apk?raw=1)** · [安装与操作指南](demo/android/README.md) · [SHA-256](demo/android/VideoOptimizationKit-Android-Demo-0.1.0.apk.sha256)

Android 9+、arm64-v8a、OpenGL ES 3.1。打开后可用内置样片体验去频闪、防抖、时域降噪、2× 插帧和自适应锐化，也可选择自己的视频，处理后对照原片并保存 MP4。体验授权已内置。

## 算法能力

| 功能 | 它解决什么问题 | 典型用途 |
| --- | --- | --- |
| 2× 视频插帧 | 在原帧间生成中间帧，提升播放流畅度，保留视频时长 | 30 fps → 60 fps、运动镜头补帧 |
| 智能调色 | 根据画面统计调整亮度、对比度和饱和度 | 暗光视频、表现偏灰的日常素材 |
| 视频防抖 | 平滑相机轨迹，通过裁切和重采样减少手持晃动 | 边走边拍、手机手持跟拍 |
| 视频去频闪 | 抑制随时间变化的曝光闪烁 | 室内灯光下出现周期性明暗变化的素材 |
| 时域降噪 | 结合相邻帧抑制随机噪点，按运动和像素差异控制历史融合 | 夜景、暗部颗粒、手机高感光度拍摄 |
| 2× 超分 | 宽高各放大两倍，在设备编码能力范围内增强细节 | 低分辨率素材合入高清视频工程 |
| 自适应锐化 | 按局部纹理增强边缘，限制过强的锐化光晕 | 轻度发软或多次压缩后细节不足的视频 |

## 平台和实测

| 平台 | SDK 形态 | 视频范围 |
| --- | --- | --- |
| iOS | XCFramework，iOS 15+，Metal | SDR。支持 HLG/PQ 10 位导出。Dolby Vision 按基础图层处理 |
| Android | AAR，API 28+，arm64-v8a，OpenGL ES 3.1 | SDR 8 位导出 |

**开发版真机记录**

iPhone 11 上用 iOS 1.0.8 Beta 4 对 27.10 秒的 1080 × 1920 SDR 素材做 2× 插帧，完整导出耗时 58.85 秒，输出 60 fps、1626 帧并保留 AAC 音轨。该数据采用单一素材和单次离线导出。实际交付版的设备、输入规格、画质和吞吐以评估结果为准。

[查看测试口径和评估建议](docs/PERFORMANCE.md)

## 效果对拍

使用程序生成的色卡演示曝光频闪。左为输入，右为去频闪结果。点击图片播放 4 秒对比。

[![去频闪效果对比](media/deflicker-preview.png)](media/deflicker-comparison.mp4)

## 接入和示例

iOS 使用 XCFramework，Android 使用 AAR。接入时先用 `VideoKitLicense` 激活，再调用文件导出接口。授权离线验签，绑定应用标识、有效期和算法范围。iOS 和 Android 可共用 JSON 编辑脚本。

| 示例 | 处理顺序 |
| --- | --- |
| [手持暗光素材](examples/restore.json) | 防抖 → 降噪 → 调色 |
| [运动镜头](examples/smooth-motion.json) | 防抖 → 2× 插帧 |
| [全功能](examples/full.json) | 全部七项串联 |

[Swift／Kotlin 接入示例](docs/QUICKSTART.md) · [JSON Schema](examples/recipe-v1.schema.json)

## 评估与源码授权

**正在给产品接入视频增强？** 欢迎联系获取评估方式、SDK 报价或商业源码授权方案。可按所需算法模块或整套能力沟通。

申请评估时请发目标平台、应用标识、典型分辨率和帧率，以及想验证的算法。采购可选择预编译 SDK 授权或商业源码授权，并按单项模块或整套沟通。

**联系与询价** · [提交 GitHub Issue](https://github.com/uu-code007/VideoOptimizationKit/issues/new?title=SDK%20evaluation%20request)

SDK 和源码的使用范围、应用内分发、更新和技术支持以双方商定的授权条件为准。
