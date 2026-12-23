# AutoDL 抢卡脚本

**简体中文** | [English](README.en.md)

![Version](https://img.shields.io/badge/version-1.1.0-2563eb)

自动抢开机、按条件创建实例，抢到后弹出系统通知。支持 AutoDL 普通容器实例。

## 安装

1. 在 Chrome / Edge 安装 [Tampermonkey](https://www.tampermonkey.net/)。
2. 点击 [安装脚本](https://raw.githubusercontent.com/zxn091651/AutoDL-GPU-Catcher/main/autodl-helper.user.js)，在油猴页面确认安装。
3. 登录 [AutoDL 控制台](https://www.autodl.com/console/instance/list)，刷新页面，点击右下角 **AutoDL 抢卡**。

如果第二步只显示代码：复制全部代码 → 油猴管理面板 → 添加新脚本 → 替换代码 → **Ctrl+S**。已有旧版时直接编辑原条目更新。

没有入口时，按油猴提示开启“允许用户脚本”或“开发者模式”，再刷新。

## 使用

- **抢开机**：选择已有实例，点击启动。无卡模式会先关机，再尝试 GPU 开机。
- **抢新实例**：选择地区、GPU、卡数、筛选条件和镜像，命名后点击启动。每个任务创建一台实例。
- **克隆**：在“抢开机”中选择克隆方式，复制系统盘和数据盘；源实例会先关机。

## 通知与运行

默认开启系统桌面通知，可在 **设置 → 测试提醒** 验证。保持浏览器运行、电脑不休眠；刷新页面后任务会恢复。

**可选微信通知**沿用 [mcp-notify 的 PushPlus 微信渠道](https://github.com/aahl/mcp-notify/blob/main/mcp_notify/other.py)。油猴直接调用 [PushPlus 消息接口](https://www.pushplus.plus/doc/guide/api.html)，无需启动 MCP 服务。

1. 在 [PushPlus](https://www.pushplus.plus/) 绑定微信，创建消息 Token。也可沿用 mcp-notify 的 `PUSH_PLUS_TOKEN` 值。
2. 打开 **设置 → 微信通知 · 可选**，勾选 **启用 PushPlus 微信通知**，填入 Token，点击 **保存设置**。
3. 点击 **测试提醒** 并查看微信。若油猴提示跨域权限，允许访问 `www.pushplus.plus`。

Token 保存在本机油猴存储中。抢卡成功时，脚本向 PushPlus 发送任务名、实例 ID 和控制台链接。取消勾选并保存可清除令牌。旧版 Server酱密钥不会沿用，也不会补发历史任务。

点击启动后会自动操作并按平台规则计费。抢到后实例仍会计费；取消任务不会关闭已经创建的实例。

## 致谢

本仓库 fork 自 [JuntaoTang/AutoDL-GPU-Catcher](https://github.com/JuntaoTang/AutoDL-GPU-Catcher)，原项目基于 [Fo-OLLL/autodl-card-helper](https://github.com/Fo-OLLL/autodl-card-helper) 修改。
