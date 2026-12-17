# 不规则动词三态练习

一个轻量的英语不规则动词练习工具：看一个形式，写出另外两个形式 + 中文意思。

## 功能

- 内置 78 个常见不规则动词
- 支持设置每轮题量：10 题 / 20 题 / 全部
- 支持给出形式：随机三选一 / 只给原型 / 只给过去式 / 只给过去分词
- 支持词库范围：全部 / 三同形 / 过去式＝过去分词 / 自定义词库
- 支持每题限时：15 秒 / 30 秒 / 不限时
- 答案可立即显示，也可答完统一显示
- 可选是否填写中文意思
- 支持单词发音、错题本、自定义词库
- 手机、电脑、一体机自适应，大屏自动放大字号

## 在线使用

直接打开：

https://isshiyue.github.io/verbs/

手机浏览器菜单选择“添加到主屏幕 / 安装应用”，即可当独立 App 使用。

## Android APK

1. 打开仓库顶部的 **Actions**
2. 进入最新的 **Build Android WebView APK**
3. 页面底部 **Artifacts** 下载 `verbs-webview-apk.zip`
4. 解压得到 `app-debug.apk`，允许未知来源后安装

APK 内置 `index.html`，不依赖 Chrome，断网也能做题，可直接发给别人安装。

## 文件说明

- `index.html`：练习主程序（单文件 HTML/CSS/JS）
- `manifest.json`、`icon.svg`、`icon-192.png`、`icon-512.png`：PWA 配置与图标
- `.github/workflows/build-apk.yml`：自动打包 Android WebView APK

## 数据说明

错题本和自定义词库保存在浏览器或 App 本地存储中，不会上传服务器；更换浏览器或清除应用数据会重置。
