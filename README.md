<div align="center">
  <img src="./assets/icon.png" width="120" alt="DoubaoType UI Enhanced 图标" />

# DoubaoType UI Enhanced

一个用于 **豆包输入法（Doubao IME）界面美化与个性化** 的 Xposed 模块，移植自 [WeType UI Enhanced](https://github.com/NEORUAA/WeType_UI_Enhanced)。

[![Android 12+](https://img.shields.io/badge/Android-12%2B-3DDC84?logo=android&logoColor=white)](https://github.com/Diandd/DoubaoType_UI_Enhanced#使用要求)
[![LSPosed](https://img.shields.io/badge/LSPosed-Modern_API_102-5C6BC0)](https://github.com/Diandd/DoubaoType_UI_Enhanced#使用要求)
![Jetpack Compose](https://img.shields.io/badge/UI-Jetpack%20Compose-blue)
[![License](https://img.shields.io/badge/License-AGPLv3-orange)](https://github.com/Diandd/DoubaoType_UI_Enhanced/blob/main/LICENSE)

</div>

---

## 功能

### 豆包输入法美化

- 自定义键盘背景颜色、透明度、模糊强度、平滑圆角与边缘高光
- 自定义按键颜色、透明度与圆角，移除按键描边和阴影
- 分别设置全局品牌强调色和候选词强调色
- 调节首选词背景的透明度与圆角，分别设置首选词和拼音的左边距
- 工具栏默认保留豆包原有的 Logo 和配色，支持导入 SVG 并调节图标大小、颜色与背景透明度
- 展开候选词或切换到功能菜单、剪贴板、常用语、表情等面板时，沿用键盘背景与圆角
- 适配定制工具栏、粘贴提示等界面与弹窗
- 「其他设备复制的图片」提示跟随输入法的候选字大小设置

### 键盘布局与按键反馈

- 全键盘、九键和数字键盘使用统一的按键样式，侧边符号栏跟随按键透明度
- 浮动键盘采用更紧凑的按键布局，普通键盘高度保持不变
- 按键文字默认使用 SF Pro，可切换为系统字体或导入自定义字体。下滑快捷键提示和气泡使用按键字体
- 拼音、候选词和展开列表默认跟随按键字体，可在「字体」中单独关闭
- 功能键图标使用 SF Symbols，回车键图标随搜索、发送、完成等操作切换
- 开启上滑输入后，数字和符号显示在字母上方
- 按住滑动时，高亮固定在最初按下的键上
- 上滑清空、下滑撤回提示跟随按键圆角，选中时在内侧显示红色或蓝色高亮
- 可选「苹果风格按键音」，普通键、删除键和操作键分别使用微信输入法对应的音效

### 按键功能

在「按键 → 按键功能」中单独设置。「下滑撤回退格」和「左右滑动退格」默认开启，「九键数字键模式」「返回键放在左下角」和「显示表情键」默认关闭。

- 「宽屏九键布局」支持在横屏和宽屏竖放时选择「跟随豆包」「分栏」或「不分栏」，默认跟随豆包
- 开启「九键数字键模式」后，合并数字符号键时点击「123」可直接进入数字九键
- 将数字九键的返回键放在左下角，符号键放在 0 左侧
- 在全键盘的「123」右侧和数字九键的空格下方显示表情键，表情和颜文字页左下角增加返回键。底排空间不足时隐藏独立符号键，可从数字页进入符号
- 从退格键向左滑动逐字删除，松手前向右滑动可逐字恢复本次删除的内容。显示英文候选词时也可使用
- 点按、长按或左滑退格后，10 秒内下滑退格键可恢复刚删的一段文字

两种退格手势仅在普通文本框中生效。拼音尚未上屏、已选中文字、输入密码或输入框禁止个性化学习时，保留输入法原有操作。临时记录最多 256 个 UTF-16 代码单元，切换输入框或收起键盘时清除。

### 下滑快捷键

- 点首页或子页左上角的键盘图标可临时切换预览布局，重新打开设置时跟随豆包当前选择的键盘类型
- 在「下滑快捷键」中点击预览里的主键，可为当前布局绑定快捷操作或自定义文字
- 支持中英文 26 键、拼音九键、数字九键、五笔和笔画，各键盘独立设置
- 自定义文字在「图标」和「文字」模式下直接显示在键面上。按键和下滑气泡会省略超出宽度的内容，松手仍输入完整文字
- 在「已绑定」中查看或修改快捷键，下滑松手执行，滑回原键取消

### 外观预览与配置管理

- 设置页支持滚动渐变模糊，配色和配置导入使用玻璃弹窗，显示效果取决于系统支持
- 实时预览键盘、候选词和工具栏，点击预览中的「你好」或字母键可直接进入对应设置
- 切换「返回键放在左下角」时，可查看数字九键底行的键位顺序
- 浅色 / 深色模式分别设置颜色、模糊强度和透明度，共用圆角、间距与图标形状
- 修改设置后自动保存，点击右上角的撤销箭头可逐步还原本次编辑
- 预览参考豆包输入法的实际按键高度，键盘配色跟随输入法当前主题
- 支持单独重置浅色配色、深色配色或通用外观
- 通过剪贴板导入、导出整套 JSON 配置，包含两套配色、通用外观、按键功能、下滑快捷键和按键音设置

### 系统相关功能

- **MIUI / HyperOS** 解锁豆包输入法的全面屏键盘优化限制，调整底栏切换键盘和剪贴板按钮的位置
- **HyperOS** 支持高级材质与系统液态玻璃，可调节模糊、折射、厚度及高光
- **ColorOS** 提供键盘质感视效选项，跟随系统的视觉模糊与流光轮廓

## 效果预览

<p align="center">
  <img src="./assets/preview/light.png" width="280" alt="按键设置页中的浅色键盘预览" />
  <img src="./assets/preview/dark.png" width="280" alt="按键设置页中的深色键盘预览" />
</p>

## 下载与反馈

- [模块下载](https://github.com/Xposed-Modules-Repo/io.github.diandd.douimehook/releases/latest) · [项目源码](https://github.com/Diandd/DoubaoType_UI_Enhanced) · [问题反馈](https://github.com/Diandd/DoubaoType_UI_Enhanced/issues)
- 请下载以 `.apk` 结尾的模块安装包。豆包输入法需单独安装。

## 使用要求

- Android 12 及以上
- LSPosed 或其他支持现代 Xposed API 102 的框架
- [豆包输入法官网安卓版](https://ime.doubao.com/h5)，当前适配版本为 1.5.13（arm64）

### 安装与启用

1. 安装模块，在 LSPosed 中启用 **DoubaoType 美化**（`io.github.diandd.douimehook`）。
2. 作用域仅勾选 **豆包输入法**（`com.bytedance.android.doubaoime`）。
3. 强行停止豆包输入法，重新调起键盘。

### 设置入口

- 点击键盘上的豆包 Logo，再点击功能菜单顶部的调色盘图标
- 点击豆包输入法「关于」页面的 Logo
- 通过桌面图标或 LSPosed 的模块设置进入，桌面图标可在「更多」中隐藏

### 常用设置

- **切换配色**　在预览下方选择「浅色」或「深色」进行编辑。修改后自动保存，弹窗内的修改在确认后保存。可在「更多」中重置外观。
- **更换字体**　在首页进入「字体」，选择「按键字体」或点击「导入字体」选择 32 MB 以内的 TTF、OTF 或 TTC 文件。导入后可在顶部预览，深浅色共用同一字体。
- **启用按键音**　在「按键 → 深浅色共用」中开启「苹果风格按键音」，同时开启豆包输入法的按键音。音量跟随豆包输入法，静音和振动模式下不播放。
- **备份配置**　在首页「配置管理」中点击「导出配置到剪辑板」，将复制的 JSON 保存到本地。配置只记录字体选择，换设备时需另行导入字体文件。
- **导入配置**　点击「导入配置」并粘贴 JSON。确认后立即保存外观、按键功能和按键音设置。导入旧版配置时，未包含的开关保留当前设置。桌面图标开关始终保留本机设置。

## 测试环境与兼容性

> 目前仅在 **HyperOS 4** 上进行过真机测试，其他系统及版本不保证能正常运行。

- 豆包输入法更新后，部分功能可能需要重新适配。
- 系统材质的可用性取决于机型、系统版本及视效开关。
- MIUI / HyperOS 底栏适配仅对豆包输入法生效，无需勾选系统框架或其他输入法。

## 开源致谢

感谢原作者 [NEORUAA](https://github.com/NEORUAA) 开源 [WeType UI Enhanced](https://github.com/NEORUAA/WeType_UI_Enhanced)

感谢项目 [MIUI_IME_Unlock (MIT)](https://github.com/RC1844/MIUI_IME_Unlock) 提供的 MIUI 全面屏键盘优化解锁功能

感谢 [miuix](https://github.com/compose-miuix-ui/miuix) 提供的 Compose UI 库

感谢 [Glasmio](https://github.com/NEORUAA/Glasmio) 提供的玻璃材质与高光实现

## 开源许可

项目源码沿用 [AGPL-3.0](https://github.com/Diandd/DoubaoType_UI_Enhanced/blob/main/LICENSE) 许可。字体、图标素材和按键音效的来源及使用说明见 [THIRD_PARTY_NOTICES](https://github.com/Diandd/DoubaoType_UI_Enhanced/blob/main/THIRD_PARTY_NOTICES)。
