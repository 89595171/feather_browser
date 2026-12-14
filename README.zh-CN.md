# Feather 浏览器（简体中文汉化版）

这是基于 [Feather Browser](https://github.com/aanneion/feather_browser) 的个人汉化分支。

## 当前汉化内容

- 浏览器主界面、地址栏、底部工具栏和菜单
- 书签、历史记录、下载、二维码、阅读模式等页面
- 配置文件管理、隐私防护和浏览器设置
- 标签页管理、搜索命令栏和天气卡片
- Android 简体中文字符串资源

## 重要说明

- 本分支以原项目功能为基础，汉化不应改变浏览器原有行为。
- 当前汉化仍在持续检查中，部分系统提示、动态网页内容、第三方网站内容或尚未覆盖的英文文案可能继续显示英文。
- 指纹预设和隐私控制不等于匿名保证；Cookie 隔离能力仍取决于 Android System WebView 版本。
- 原项目采用 MIT License。原作者版权声明和许可证继续保留。

## 构建

推荐使用 JDK 21 和 Android SDK Platform 36。构建 Debug APK：

```bash
./gradlew :app:assembleDebug
```

APK 通常输出到 `app/build/outputs/apk/debug/`。

Release 构建沿用原项目的签名要求。请勿把 keystore、密码或签名私钥提交到仓库。

## 上游项目

- 源项目： https://github.com/aanneion/feather_browser
- 本汉化分支： https://github.com/89595171/feather_browser/tree/chinese
