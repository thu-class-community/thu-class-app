# THU Class

<p align="center">
  <img src="icon.svg" width="112" alt="THU Class" />
</p>

**THU Class** 是面向清华班级的班务应用：基于清华云盘群组资料库，把班级公告、活动、日程、班委会、相册、资料库、共同记忆与成员角色集中在一个应用里，Windows 与 Android 共用同一套云盘数据。

> 本仓库是 **THU Class 的发布仓库**，用于存放安装包与更新日志；源代码仓库不在此公开。

## 下载安装

前往本仓库的 [Releases](../../releases/latest) 页面下载最新版本：

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| Windows 10/11 x64 | `THUClass_<版本>_x64-setup.exe` | 安装包（推荐），需要系统已安装 WebView2 Runtime（Windows 11 自带） |
| Windows 便携版 | `THUClass-windows-x64.zip` | 解压后保持 `THUClass-windows-x64.exe` 与 `WebView2Loader.dll` 在同一目录运行 |
| Android 7.0+（arm64-v8a） | `THUClass-android-arm64.apk` | 允许「安装未知来源应用」后安装 |

> 如果系统提示来源未知或风险提示，请确认安装包来自本仓库 Releases 页面。

## 主要功能

- **总览 / 公告 / 活动 / 日程 / 班委会 / 相册 / 资料库 / 共同记忆 / 成员与角色**
- **清华云盘同步**：登录清华云盘账号后即可使用，数据保存在班级云盘资料库中，与 OneTHU 班务插件版天然互通
- **活动关联**：在活动详情中直接新建或关联已有日程、问卷/报名链接
- **相册**：照片支持简短描述、记录上传者、按权限删除（本人可删自己的照片，三驾马车与辅导员可删全部）
- **资料库**：文件上传/下载/预览/删除，记录上传者
- **移动端**：底部导航（总览 / 活动 / 相册 / 更多 / 设置）、移动端适配的日程与成员页面、Android 桌面小部件
- **自动检查更新**：启动时检测本仓库最新 Release，发现新版本会提示并跳转下载
- **界面**：配色对齐 THUInfo，支持桌面与手机屏幕

## 系统要求

- **Windows**：Windows 10 / 11 x64，WebView2 Runtime
- **Android**：Android 7.0 及以上，arm64-v8a 设备

## 更新说明

应用启动时会自动检查本仓库的最新 Release；也可以手动前往 [Releases](../../releases/latest) 查看版本更新并下载安装包。覆盖安装即可保留原有登录与班级绑定。

## 致谢

感谢 [OneTHU](https://github.com/smartThise/OneTHU) 及其贡献者提供的清华云盘客户端实现、插件生态与登录方案参考（MIT License）；感谢清华大学云盘（Seafile）提供的存储服务。
