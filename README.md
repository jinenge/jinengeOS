# 进恩哥系统 3.3

把网站做成一台手机桌面的网页系统：`index.html` 是桌面外壳，其余页面在桌面的 iframe 里打开，纯静态文件即可运行，不需要后端管理界面。本项目由 **进恩哥**、**豆包** 共同完成。

- 在线预览：<https://jinenge.us.kg>
- 当前版本：**3.3**
- 许可协议：AGPL-3.0
- 桌面与子页之间全靠 `postMessage` 通信（`switchActivity` / `backPage` / `addApp` / `removeApp` / `devConfig` / `refreshDisplay`），所以要用 `http://` 或 `https://` 打开；直接双击 `file://` 打开会丢掉这部分通信。

## 目录与文件

| 位置 | 说明 |
| --- | --- |
| `index.html` | 桌面外壳：状态栏、图标网格、控制中心、亮度/壁纸、报时模块、消息总线 |
| `AppStore.html` + `apps.json` | 应用商店，读 `apps.json` 清单，可安装 / 卸载第三方应用 |
| `FileManager.html` | 文件管理器，含下载管理列表 |
| `ToolBox.html` + `toolbox/` | 工具箱入口 + 四个小工具：`calc` 计算器、`clock` 时钟、`compass` 指南针、`flash` 手电筒 |
| `MusicPlayer.html` | 音乐播放器 |
| `LocalNote.html` | 本地笔记 |
| `calendar.html` / `contacts.html` / `phone.html` / `mms.html` / `msgChat.html` | 日历、通讯录、拨号、短信、会话页 |
| `Settings.html` + `Settings-*.html` | 设置主页与子页：显示、应用、电池、开发者选项、关于设备 |
| `update.html` | 客户端更新页（下载入口） |
| `voice/` | 报时语音包（24 段整点 + 1 段提示音） |
| `images/` | 壁纸等图片资源 |
| `图标/`、`工具箱/` | 站点侧中文资源目录（桌面里的小游戏、其他云盘、公共留言板入口指向这里） |
| `openlist/`、`app/gkd/` | 附带的 PHP / 配置子项目 |
| `.github/workflows/static.yml` | 推送到 `main` 后自动把仓库整体发布到 GitHub Pages |
| `CNAME` | 自定义域名 `jinenge.us.kg` |
| `Desktop.html` | 旧版桌面（3.3 桌面已改为 `index.html`，此文件保留兼容） |

## 部署

1. **GitHub Pages（推荐）**：推送到 `main`，仓库自带的 `static.yml` 会把根目录整体部署，`CNAME` 已绑定 `jinenge.us.kg`。
2. **自有服务器**：把根目录静态文件放进网站根目录；支持 PHP 的机器可一并启用 `openlist/`、`app/gkd/`。
3. 修改桌面里各个快捷方式指向的站点，就是自己的「手机桌面」了。

## 3.3 更新内容

- **桌面 `index.html` 重写**：新界面、控制中心快捷开关、亮度滑杆、动态渐变 / 自定义壁纸、字体缩放、屏幕超时；桌面通知条提示「3.3 系统已经增加下载管理」。
- **新增 `Settings-Display.html` 显示设置页**：亮度、自动亮度、深色主题、灰度（单色）、护眼模式、壁纸（动态渐变 / 默认壁纸 / 图片网址 / 本地图片自动压缩）、屏幕超时、字体大小。与桌面共用同一套 `localStorage` 键，改完通过 `refreshDisplay` 消息让桌面即时生效。
- **新增 `images/wallpaper.jpg`** 默认壁纸。
- **新增 `toolbox/`** 计算器、时钟、指南针、手电筒四个小应用。
- **新增 `voice/`** 整点 / 半点报时语音包。
- **更新 `FileManager.html`**（下载管理）、`ToolBox.html`、`AppStore.html`。
- **设置子页统一用普通连字符命名**（`Settings-Apps.html`、`Settings-Battery.html`、`Settings-DevOptions.html`、`Settings-AboutDevice.html`、`Settings-Display.html`），与 3.3 的 `Settings.html` 引用一致。

## 版本记录

- **3.3**：重写桌面、新增显示设置页、工具箱小应用、报时语音包、下载管理。
- **3.1**：新版 UI 界面与桌面图标、通知栏、第三方软件卸载、亮度调节，更新拨号 / 通讯录 / 短信。
- **3.0**：首版，用 HTML + PHP 把网站做成 Android 风格桌面，功能以快捷方式为主。

---

# 进恩哥系统客户端更新（`update.html`）
> 页面地址：https://jinenge.us.kg/favicon.png
> 页面标题：进恩哥系统客户端更新

## 界面信息
- 背景：冷深蓝渐变 `#08081a → #0c0c2c → #060622`
- 标题文字：进恩哥系统客户端更新通道
- 图标：盾牌对勾图标
- 卡片样式：毛玻璃半透明卡片，圆角 20px
- Logo：https://jinenge.us.kg/%E5%9B%BE%E6%A0%87/logo.png

## 📦 进恩哥系统 V3.1（当前 `update.html` 的内容）
**更新内容：**
1. 更新：新版 UI 系统界面
2. 更新：桌面图标新版
3. 新增：通知栏功能
4. 新增：第三方软件功能卸载
5. 新增：亮度调节功能
6. 更新：拨号，通讯录，短信功能

> 连续点击版本号 3.0 开启开发者模式
> 更新时间：2026 年 11 月 21 日

✅ 下载地址：`（https://github.com/jinenge/jinengeOS/releases/）下载客户端`

---
## ⚠️ 注意
该应用仅对安卓系统开发，iOS 版本暂时不做开发，本应用没对各大应用商店上架，仅供学习参考使用，请于 24 小时内从您的设备中进行删除 / 卸载操作，感谢您的支持！

---
## 🧩 页面 JS 逻辑说明
1. 下载计数：使用 `localStorage` 键名 `jinenge_download_click_count`，点击下载自增计数，页面不显示数字
2. 返回按钮 `goBack()`：向父页面发送 `postMessage` 消息 `{"type":"backPage"}`
3. 拦截浏览器物理返回键（popstate），触发自定义返回事件
4. 下载跳转函数 `go(path)`：先计数，再跳转链接

---
## 样式要点（备忘）
- 标题渐变文字：`#88ccff` → `#b39dff`
- 按钮渐变：`#5c2fc2` → `#0099cc`
- 提示框边框：红色半透边框，警告文字红色
- 适配：移动端竖屏自适应，最大宽度 640px 居中

## 声明
本项目仅用于学习与技术交流，不上架任何应用商店。第三方图标、音频等资源版权归原作者所有，如有侵权请联系删除。使用产生的任何后果由使用者自行承担。
