# 收藏夹 TG 版 · 团队工作台

基于 Google 表格存储 + 双通道 **OTA 自动热更新** 的 Telegram 风格团队协作工作台。

## ✨ 在线使用与桌面/手机安装（100% 原生系统通知）

1. **直接打开网页版（GitHub Pages 顶级 HTTPS 域名，无 Google iframe 沙箱限制）**：
   - 打开本仓库的 GitHub Pages 地址：`https://js22255566-cyber.github.io/shoucangjia-tg/`
   - 登录后进入 **左上角头像 → 消息通知 → 一键开启操作系统原生通知**，即可直接调用 **macOS / Windows / Android / iOS 系统通知中心**！
2. **一键安装为电脑 / 手机独立桌面 App（PWA）**：
   - **电脑 Chrome / Edge**：点击地址栏右侧的 **「安装 收藏夹 TG 版」图标**（或在设置 → 消息通知里点「📲 一键安装为桌面独立 App」），即可固定到 Mac 程序坞 / Windows 任务栏，拥有独立无地址栏窗口 + 未读角标 + 系统原生通知。
   - **iPhone / iPad（Safari）**：点底部「分享」→「添加到主屏幕」。
   - **安卓（Chrome）**：点右上角「⋮」→「安装应用 / 添加到主屏幕」。
3. **自动热更新（免维护）**：
   - 以后后台在 Google Apps Script 发布新版本后，**无需再修改本 GitHub 仓库**，所有已打开的网页、PWA 桌面应用和 Pake 客户端都会自动拉取最新界面热更新！

## 📦 可选：使用开源 Pake 打包 5MB 原生 Mac `.dmg` / Win `.msi`

- **云端一键自动打包**：打开本仓库顶部 **Actions → Build Pake Desktop App (Mac & Windows) → Run workflow**，几分钟后即可直接下载编译好的 Mac `.dmg` 与 Windows 安装包。
- **本机命令行打包**（需 Node.js + Rust）：
  ```bash
  npx pake-cli https://js22255566-cyber.github.io/shoucangjia-tg/ --name "收藏夹" --width 1180 --height 800 --show-system-tray
  ```
