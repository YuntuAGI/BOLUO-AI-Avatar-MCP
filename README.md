# BOLUO AI Avatar MCP · 菠萝数字人口播

[English guide](README.en.md) · [接入向导](https://boluoagi.com/agent/install?lang=zh) · [图文教程](https://boluoagi.com/zh/avatar-mcp) · [纯数字人视频](https://boluoagi.com/zh/ai-avatar) · [费用换算](https://boluoagi.com/zh/pricing#avatar-cost)

在 AI 助手里交一段口播稿，或用自己的录音驱动已授权的形象。菠萝生成纯数字人口播视频，保留干净的人声和画面，方便你后续剪辑。

**远程服务** `https://boluoagi.com/mcp` · Streamable HTTP · OAuth 2.0 + PKCE

本仓库提供官方接入文档和客户端配置。生成在菠萝云端完成。使用服务需要菠萝账号，数字人口播需要相应会员权益和积分，图片免费体验不含口播。

## 1. 连接你的助手

选择一种方式即可。使用已有配置时，只合并 `boluo` 这一项，保留其他服务。完成连接时，请在浏览器核对 `boluoagi.com`、当前账号和授权范围。

| 客户端 | 操作 | 配置示例 |
| --- | --- | --- |
| WorkBuddy | 从接入向导下载并打开项目包，在「插件 → MCP 服务器」启用 boluo | [WorkBuddy](examples/workbuddy.json) |
| 豆包 | 使用支持个人插件的版本，在接入向导下载豆包配置，按提示创建插件 | [豆包](examples/doubao.json) |
| Cursor | 使用向导安装，或将服务加入项目的 `.cursor/mcp.json` | [Cursor](examples/cursor.json) |
| VS Code | 使用向导安装，或合并到项目的 `.vscode/mcp.json`，启动 boluo | [VS Code](examples/vscode.json) |

### Codex CLI

```sh
codex mcp add boluo --url https://boluoagi.com/mcp
```

如果添加时没有打开授权页，再运行 `codex mcp login boluo`。

### Claude Code

```sh
claude mcp add --transport http --callback-port 8787 boluo https://boluoagi.com/mcp
```

在 Claude Code 中打开 `/mcp`，选择 boluo 完成授权。

### 手动配置

下面是 Cursor 的完整示例。VS Code 使用上表中的 `servers` 格式。其他客户端需要同时支持远程 HTTP、OAuth 和菠萝接受的回调地址。

```json
{
  "mcpServers": {
    "boluo": {
      "url": "https://boluoagi.com/mcp"
    }
  }
}
```

## 2. 先检查连接

把这句话发给助手，检查工具列表即可，无需提交生成任务。

> 只列出菠萝口播已连接的工具名和用途。不要调用任何工具，不上传文件，不生成视频。

| 工具 | 用途 |
| --- | --- |
| `boluo_talk_upload` | 获取视频或录音的本人上传页面，查询上传结果 |
| `boluo_talk_create` | 用文案或已上传的录音发起口播请求，按提示核对设置与费用 |
| `boluo_talk_status` | 按原请求编号查看进度，完成后返回站内作品链接 |

## 3. 做第一条口播

在菠萝「纯数字人」中提前选好默认形象和音色。只使用本人或获得授权的形象、声音和稿件。

**文案配音** · 下面的请求会进入生成流程，可能消耗积分。先确认没有开启下一条自动授权。

> 用菠萝默认形象和音色做一条纯口播，逐字使用这句稿子「今天教你一招，把手机放到和眼睛一样高的位置，拍出来的视角会更自然。」只提交一次，保留请求编号，等我本人确认报价。

**原声对口型** · 复用已处理的形象，上传自己的录音可以省去文字配音费。视频生成仍按实际用量计费。

> 先给我菠萝的录音上传入口。等我传完，用这段原声和默认形象做纯口播，不要重新配音。把确认页面交给我。

默认由本人在官网核对素材和预计积分。可以在「我的 → MCP 接入」设置一次性上限，有效期 10 分钟。任务完成后登录「作品」查看视频。可用[费用换算器](https://boluoagi.com/zh/pricing#avatar-cost)估算多条同价视频的积分成本，会员费另计。

## 常见问题

- **直接打开服务地址出现 401？** 这是需要授权的接口。请从[接入向导](https://boluoagi.com/agent/install?lang=zh)启动连接。若回调不被接受，换用上表的官方配置并重新授权。
- **助手读不到本地录音？** 远程服务无法读取电脑路径，请让助手提供上传页面，由本人登录上传。
- **连接断了，怎么避免重复生成？** 保留原 `requestKey`，先查进度。新任务使用新编号。详见[请求与恢复示例](examples/requests.md)。
- **如何断开？** 在「我的 → MCP 接入」撤销连接。不要把令牌、授权链接、用户素材或私人作品链接发到公开 Issue。

公开范围限本文档和接入示例。服务端实现、模型和部署环境由菠萝维护，本仓库不提供自托管版本。
