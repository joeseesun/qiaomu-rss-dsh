# RC5 操作验收

2026-12-24，官方 DeepSeek Harness 0.3.0-rc.5、Node.js 24.22.3 和 Cordis 4.2.1。

项目检查、构建和包检查通过。RC5 在独立 Web profile 安装启动并核对安装文件。独立 Web 中打开 RSS 并使用搜索框。工具调用列出频道并检查不存在的订阅移除。未验收私人 FreshRSS 账号。

RC5 调整 PowerShell 工具参数及前台命令转后台时的状态显示。本插件不依赖 PowerShell 工具的参数接口。保留 RC4 兼容声明，增加 RC5。更早宿主版本未在本轮重新运行。

## 恢复

先备份 profile 数据。在无活跃操作时安装上一版本包，并使用匹配宿主。旧包见项目 Releases。
