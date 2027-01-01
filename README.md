<div align="center">
  <img src="./assets/icon.png" width="120" alt="DoubaoType UI Enhanced 图标" />

# DoubaoType UI Enhanced

一个以 **豆包输入法（Doubao IME）界面美化与个性化** 为主要功能的 Xposed 模块，移植自 [WeType UI Enhanced](https://github.com/NEORUAA/WeType_UI_Enhanced)。

[![Android 12+](https://img.shields.io/badge/Android-12%2B-3DDC84?logo=android&logoColor=white)](https://github.com/Diandd/DoubaoType_UI_Enhanced#使用要求)
[![LSPosed](https://img.shields.io/badge/LSPosed-Modern_API_102-5C6BC0)](https://github.com/Diandd/DoubaoType_UI_Enhanced#使用要求)
[![License](https://img.shields.io/badge/License-AGPLv3-orange)](https://github.com/Diandd/DoubaoType_UI_Enhanced/blob/main/LICENSE)

[下载模块](https://github.com/Xposed-Modules-Repo/io.github.diandd.douimehook/releases/latest) · [项目源码](https://github.com/Diandd/DoubaoType_UI_Enhanced) · [问题反馈](https://github.com/Diandd/DoubaoType_UI_Enhanced/issues)

</div>

## 功能

- **键盘美化**　自定义背景、按键、候选栏和工具栏样式，浅色与深色可分别配色
- **自定义字体**　选用系统字体或导入字体文件，拼音和候选词可跟随按键字体
- **下滑快捷键**　下滑按键即可复制、粘贴或输入自定义文字，各键盘布局可单独设置
- **退格手势**　按住退格键左滑逐字删除，松手前右滑恢复，退格后 10 秒内下滑可撤回
- **键盘布局**　支持宽屏九键分栏、「123」直达数字九键、返回键换位和独立表情键
- **配置分享**　通过剪贴板导入、导出 JSON 配置，自定义字体文件需单独导入

## 设置截图

| 设置首页 | 下滑快捷键 | 自定义字体 |
| :---: | :---: | :---: |
| ![设置首页与拼音九键](./assets/preview/home.png) | ![数字九键的下滑快捷键设置](./assets/preview/shortcuts.png) | ![导入霞鹜文楷后的 26 键与候选词](./assets/preview/fonts.png) |

## 使用要求

- Android 12 及以上，LSPosed 或其他支持现代 Xposed API 102 的框架
- [豆包输入法安卓版](https://ime.doubao.com/h5)（arm64），适配版本见 [发布说明](https://github.com/Diandd/DoubaoType_UI_Enhanced/releases/latest)

> 仅在 **HyperOS 4** 上进行过真机测试，其他系统及版本不保证能正常运行。

## 安装与使用

1. 安装模块，在 LSPosed 中启用 **DoubaoType 美化**，作用域仅勾选 **豆包输入法**（`com.bytedance.android.doubaoime`）
2. 强行停止豆包输入法，重新调起键盘
3. 点击键盘上的豆包 Logo，再点击菜单顶部的调色盘图标进入设置

也可通过桌面图标、LSPosed 模块设置或豆包输入法「关于」页的 Logo 进入设置。

## 开源致谢

- 感谢原作者 [NEORUAA](https://github.com/NEORUAA) 开源 [WeType UI Enhanced](https://github.com/NEORUAA/WeType_UI_Enhanced)
- 感谢 [MIUI_IME_Unlock (MIT)](https://github.com/RC1844/MIUI_IME_Unlock) 提供的 MIUI 全面屏键盘优化解锁功能
- 感谢 [miuix](https://github.com/compose-miuix-ui/miuix) 提供的 Compose UI 库
- 感谢 [Glasmio](https://github.com/NEORUAA/Glasmio) 提供的玻璃材质与高光实现

## 开源许可

项目源码沿用 [AGPL-3.0](https://github.com/Diandd/DoubaoType_UI_Enhanced/blob/main/LICENSE) 许可。字体、图标和按键音效的来源及使用说明见 [THIRD_PARTY_NOTICES](https://github.com/Diandd/DoubaoType_UI_Enhanced/blob/main/THIRD_PARTY_NOTICES)。
