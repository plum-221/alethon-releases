# Alethon — 本地 AI 视频去水印 / 物体移除工具

> 把视频和图片里的**水印、字幕、台标 logo、路人杂物**整块重画掉——不是打码抹糊，
> 而是让 AI 把被遮住的画面补出来，接得上周围的纹理。**全程本机运行，画面不上传任何服务器。**

[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-下载-0078D4?logo=microsoftstore&logoColor=white)](https://apps.microsoft.com/detail/9N13GZV3X3VV)
[![直接下载](https://img.shields.io/github/v/release/plum-221/alethon-releases?label=直接下载%20.exe&color=success)](https://github.com/plum-221/alethon-releases/releases/latest)
![平台](https://img.shields.io/badge/平台-Windows%2010%2F11-lightgrey)
![价格](https://img.shields.io/badge/价格-免费-brightgreen)

---

## 安装

**三选一，装完都一样。**

| 方式 | 怎么装 |
|---|---|
| 微软商店（推荐） | [apps.microsoft.com/detail/9N13GZV3X3VV](https://apps.microsoft.com/detail/9N13GZV3X3VV) |
| 直接下载 | [最新 Releases](https://github.com/plum-221/alethon-releases/releases/latest) 里的 `Alethon-Setup-x.y.z.exe` |

<!-- winget 清单已备好但尚未合入 microsoft/winget-pkgs，合并后把下面这行放回上表：
| winget | `winget install alethon` |
-->


按用户安装，**不需要管理员权限**，装在 `%LOCALAPPDATA%\Programs\Alethon`。
静默安装参数 `/S`。

---

## 它和普通去水印工具差在哪

- **不靠模糊涂抹。** 普通工具是把那块糊掉，区域越大越明显；
  Alethon 让模型把被遮挡的画面重新画出来，接得上周围的纹理和内容。
- **挑选不用手涂。** 鼠标停在目标上就高亮，点一下选中，淡到几乎看不见的水印也能挑出来。
- **按镜头分段。** 视频切镜后水印会换位置，Alethon 一段一条轨、各管各的，
  哪段不满意只重跑哪段，不用整条重来。
- **图片同样适用。** 单张照片去水印、去杂物、修画面一样处理。
- **全本地。** 没有账号、不联网上传素材、没有水印额度和试用期。

## 消除引擎

| 引擎 | 用途 | 是否随包 |
|---|---|---|
| 标准修复 | 实拍画面、照片 | **随安装包附带，装完即用** |
| 动漫修复 | 动画 / 插画画面 | 可选，按需下载 |
| 稳定视频修复 | 跨帧一致、不闪烁 | 可选，按需下载 |
| 高清补画增强 | 提升重画区域清晰度 | 可选，按需下载 |

## 常见用途

素材二次创作前清理多余标记 · 去掉自己作品上的旧水印 · 移除照片里的路人和杂物 ·
清理临时字幕 · 老素材画面修补。

---

## 系统要求

- Windows 10 1809（17763）或更高 / Windows 11，64 位
- 约 1GB 安装空间（含标准引擎）
- 纯 CPU 可跑；有独显会明显更快

## 诚实声明

重画出来的像素是 **AI 算出来的**，不是原片里真实存在的内容。画面能接得上，
但那不等于"原本被挡住的真实画面"。

请在合法、且你拥有相应权利的素材上使用；用于需要如实记录的场合请谨慎。
**请勿用于去除他人享有版权的水印或规避内容保护。**

---

## 链接

- 微软商店：https://apps.microsoft.com/detail/9N13GZV3X3VV
- 问题反馈：https://github.com/plum-221/alethon-releases/issues
- 隐私政策：https://alethon-privacy.pages.dev/

免费软件 · Copyright © 2026 plum-221
