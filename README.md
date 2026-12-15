# 抖音搜索净化 · DouyinSearchCleaner

隐藏抖音搜索页的**「猜你想搜」推荐词块**，保留搜索框、搜索历史和下面的热榜。

![效果图](https://raw.githubusercontent.com/SemperCrescit/dyclean/main/docs/screenshot.jpg)

## 特性

- 两套页面模板都覆盖：直接点搜索框、搜过词后再回到搜索页
- **不闪现**：在绘制前拦截（`OnPreDrawListener`），词块一帧都不会出现在屏幕上
- **不留空白**：隐藏后把下方内容整体上移补位
- 不依赖资源 id（抖音每版都混淆），按 Lynx 元素结构 + 几何定位
- 不误伤：只在搜索中间页生效，排除结果页视频瀑布流

## 安装

1. 安装 APK（桌面无图标属正常，纯模块）
2. LSPosed → 模块 → 勾选「抖音搜索净化」
3. 作用域勾选「抖音」
4. 强制停止抖音后重新打开

要求：Android 5.0+（minSdk 21）、LSPosed / EdXposed。作用域：`com.ss.android.ugc.aweme`。

## 源码

https://github.com/SemperCrescit/dyclean

## 声明

仅供个人学习自用。使用第三方客户端修改工具可能违反抖音用户协议，风险自负。

MIT License
