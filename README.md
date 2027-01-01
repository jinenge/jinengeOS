# 进恩哥系统 3.3

把网站做成一台手机桌面的网页系统：`index.html` 是桌面外壳，其余页面在桌面的 iframe 里打开，纯静态文件即可运行，不需要后端管理界面。本项目由 **进恩哥**、**豆包** 共同完成。

- 在线预览：<https://jinenge.us.kg>
- 当前版本：**3.3**
- 客户端下载：[下载中心](https://jinenge.us.kg/update.html) —— 安卓 `JinengeOS-3.3.apk`（4.8 MB / build 18）、Windows 电脑版 `JinengeOS-3.3-Windows.zip`（151 MB / 绿色免安装），均在 [Releases](https://github.com/jinenge/jinengeOS/releases/tag/v3.3) 里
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
| `update.html` | 客户端下载中心：安卓 APK 与 Windows 电脑版双端入口，按钮直连 Releases 资产 |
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
- **客户端双端发布**：安卓 APK 升到 build 18（内置新的显示设置页）；新增 **Windows 电脑版**（Electron 桌面客户端，绿色免安装，与安卓同版本 3.3，下载文件自动落到「下载\进恩哥系统」）。
- **`update.html` 重做**：从 3.1 单端更新页改写成「一套桌面，两种入口」的双端下载中心，安卓红色卡 / Windows 青色卡并排，含版本号、体积、系统要求、安装方式、安装步骤与注意条款，按钮直连 Releases 资产。

## 版本记录

- **3.3**：重写桌面、新增显示设置页、工具箱小应用、报时语音包、下载管理；同时发布安卓（build 18）与 Windows 电脑版双端客户端，下载页改为双端入口。
- **3.1**：新版 UI 界面与桌面图标、通知栏、第三方软件卸载、亮度调节，更新拨号 / 通讯录 / 短信。
- **3.0**：首版，用 HTML + PHP 把网站做成 Android 风格桌面，功能以快捷方式为主。

---

# 客户端下载中心（`update.html`，3.3 双端版）
> 页面地址：https://jinenge.us.kg/update.html
> 页面标题：进恩哥系统 · 客户端下载中心

## 界面信息
- 背景：深黑红底 + 两个径向光晕（红 `--red` / 青 `--cyan`）
- 主视觉标题：一套桌面，两种入口
- 右上角：`V3.3` 圆角胶囊徽标
- 卡片样式：毛玻璃半透明卡片，圆角 20px；安卓卡红橙、Windows 卡青蓝
- Logo：https://jinenge.us.kg/图标/logo.png

## 📦 进恩哥系统 V3.3（当前 `update.html` 的内容）

**版式顺序：** 顶栏（返回键 + Logo + `V3.3` 徽标）→ 主视觉「一套桌面，两种入口」→ 安卓 / Windows 双卡片 → V3.3 更新内容 → 双端安装说明 → 注意条款 → 页脚（站点首页 + 全部版本 / 历史版本）。

**两张卡片字段一致：**

| 平台 | 版本号 | 体积 | 系统要求 | 安装方式 | 下载按钮 |
| --- | --- | --- | --- | --- | --- |
| 安卓版 APP | 3.3（build 18） | 4.8 MB | Android 6.0 及以上 | 直接安装 APK | 直连 `JinengeOS-3.3.apk` |
| Windows 电脑版 | 3.3（3.3.0.0） | 151 MB | Win 10 / 11 64 位 | 解压后运行 `进恩哥系统.exe` | 直连 `JinengeOS-3.3-Windows.zip` |

飞牛版安装：登录飞牛账号后台- 应用中心 →「手动安装」→ 选这个 fpk → 桌面出现「进恩哥系统」图标，状态变「运行中」后点开，整套网页桌面就在飞牛窗口里跑。
​
- 直接地址也能用： http://<你的NAS地址>:8973/ 
​
- 装到  /var/apps/jinenge-system ，网页在  target/www ，只有你 3.3 源码那 54 个文件，一字未改，2.1MB，纯静态完全离线；不依赖 Docker、不拉镜像、不联网也能开。
 
架构与依赖
 
-  platform = all ，x86 和 ARM 的飞牛都能装，包里没有二进制。
​
- 只要系统有  python3 （飞牛自带）就用它起一个本地静态服务；万一没有，脚本会自动落在  busybox httpd  兜底，不会卡死在启动。
 
生命周期是真做了的，不是只丢文件：应用中心点「启动 / 停止」走  cmd/main ，安装完自动拉起、卸载前自动停、升级前停后起、改设置后重启；pid 文件在  var/server.pid ，日志在  var/server.log 。
> 桌面连点版本号 `3.0` 三次开启开发者模式
> 更新时间：2027 年 1 月 1 日

✅ 下载地址：按钮直连 Releases 资产（`https://github.com/jinenge/jinengeOS/releases/download/v3.3/…`）。仓库里不放 151 MB 的客户端包，避免撞上 GitHub 单文件 100 MB 的限制。

---
## ⚠️ 注意
该应用仅对安卓与 Windows 平台开发，iOS 版本暂时不做开发，本应用没对各大应用商店上架，仅供学习参考使用，请于 24 小时内从您的设备中进行删除 / 卸载操作，感谢您的支持！

---
## 🧩 页面 JS 逻辑说明
1. 下载计数：安卓用 `localStorage` 键名 `jinenge_download_click_count`、电脑版用 `jinenge_pc_download_click_count`，点击对应按钮自增，页面不显示数字
2. 返回按钮 `goBack()`：向父页面发送 `postMessage` 消息 `{"type":"backPage"}`
3. 拦截浏览器物理返回键（popstate），触发自定义返回事件
4. 下载按钮不再走 `go(path)`：`<a class="dl">` 直接指向 Releases 直链，`onclick` 只负责计数，下载交回浏览器

---
## 样式要点（备忘）
- 背景：深黑红底 + 两个径向光晕（装饰球用 `--red` / `--cyan`）
- 平台主色：安卓红橙渐变、Windows 青蓝渐变；卡片图标底与下载按钮同色
- 标签色：`新增` 绿、`更新` 红、`修复` 黄
- 提示框：红色半透明边框，警告文字红色
- 适配：移动端竖屏自适应，最大宽度 640px 居中；380px 以下收紧标题字号与卡片内边距

## 声明
本项目仅用于学习与技术交流，不上架任何应用商店。第三方图标、音频等资源版权归原作者所有，如有侵权请联系删除。使用产生的任何后果由使用者自行承担。
