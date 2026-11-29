# xjp-invite-calling
# 习近平邀请你视频通话

这是一个对 CCTV News 原 H5 页面进行的本地复原项目。

## 项目缘由

原网页：

https://h5.cctvnews.cctv.com/szdh2023/index.html

在尝试访问原网页时，页面已经无法正常打开。为了尽可能找回原页面，我通过 Internet Archive（互联网档案馆 / Wayback Machine）查找了该网页的历史存档，并从存档中获取 HTML、CSS、JavaScript、图片、音频及视频等页面资源，再整理成本地目录，尝试在浏览器中复原页面。

本项目的目的，是保存和复现一个原网页无法正常访问的历史页面，方便离线查看、研究其前端结构与交互效果。

## 资源来源

- **原网页**：CCTV News H5 页面  
  https://h5.cctvnews.cctv.com/szdh2023/index.html
- **网页存档**：Internet Archive / Wayback Machine
- **使用的存档时间**：2026-09-24 04:38:22（存档时间，以 Wayback Machine 页面记录为准）
- **存档入口**：  
  https://web.archive.org/web/20260924043822/https://h5.cctvnews.cctv.com/szdh2023/index.html

HTML、CSS、JavaScript 及媒体资源均以该网页历史存档中能够取得的内容为基础。部分资源路径为适配本地目录而调整为相对路径；页面主体结构、样式和原有脚本尽量保持原样。

## 项目结构

```text
习近平邀请你语音通话/
├── README.md
├── index.html
├── style.css
└── assets/
    ├── images/
    │   ├── avatar.png
    │   ├── bg.png
    │   ├── bmp1.png
    │   ├── bmp2.png
    │   ├── favicon.svg
    │   ├── iphone.png
    │   ├── logo.png
    │   └── ring.mp3
    ├── libs/
    │   ├── anime.min.js
    │   ├── jquery-3.6.0.min.js
    │   ├── player.min.js
    │   ├── share.js
    │   └── widget.min.js
    └── video/
        └── index.mp4
```

## 本地运行

1. 将整个项目目录完整保存到设备。
2. 确认 `index.html`、`style.css` 和 `assets` 目录处于同一级目录。
3. 使用浏览器打开 `index.html`。

如果浏览器限制本地文件访问，可以在项目根目录启动静态 HTTP 服务。例如，在电脑或 Termux 中安装 Python 后运行：

```bash
cd "习近平邀请你语音通话"
python -m http.server 8000
```

然后在同一设备的浏览器中访问：

```text
http://127.0.0.1:8000/
```

## 复原说明

- 页面主要面向手机竖屏浏览。
- 页面图片、音频、视频及 JavaScript 库保存在 `assets/` 中。
- CSS 图片路径已调整为相对于项目根目录的本地路径，例如 `./assets/images/bg.png`。
- 原 HTML 中仍保留部分外部脚本引用，例如百度统计和微信 JS SDK；分享脚本也可能请求原站接口。
- 因此，本项目的页面主体资源可以从本地加载，但不保证所有功能完全离线可用。

## 版权与免责声明

本项目是个人进行的网页存档整理与技术复原，不是 CCTV News 或相关机构发布、运营或授权的官方项目。

网页原始内容、图片、音视频及相关代码的版权和其他权利归其各自权利人所有。Internet Archive 仅作为历史网页存档来源，不代表其拥有这些内容的版权。

本项目仅用于历史网页保存、前端技术学习和个人研究。请勿将复原页面冒充官方页面，或用于误导他人。
