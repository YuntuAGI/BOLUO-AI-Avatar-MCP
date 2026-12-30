# 请求与恢复示例 · Requests and recovery

[中文](../README.md) · [English](../README.en.md)

这些 JSON 是 MCP 工具的参数示例。新操作请用新的随机编号（12–80 位英文字母、数字、下划线或短横线）。示例不会自行执行。创建任务可能消耗积分。

These are MCP tool arguments. Replace each example key with a unique random string of 12–80 letters, digits, underscores or hyphens for a new operation. Keep the same key for status checks. Creating a video can incur charges.

## 文字口播 · Script

`boluo_talk_create` · 使用已授权的默认形象和音色。Use your authorized default presenter and voice.

```json
{
  "requestKey": "example_script_001",
  "text": "把手机架到眼睛的高度，再试一次。"
}
```

## 原声口播 · Recorded voice

1. `boluo_talk_upload` · 获取上传页面，由本人登录上传。Use the personal upload page and sign in to upload your recording.

```json
{
  "requestKey": "example_upload_002",
  "kind": "audio"
}
```

2. 用相同参数再次查询上传结果，拿到 `uploadId` 后替换下方占位符。Call the upload tool again with the same arguments. Replace the placeholder with the returned `uploadId`.

3. `boluo_talk_create` · 为生成操作使用新编号。Use a separate key to create the video.

```json
{
  "requestKey": "example_audio_003",
  "audioUploadId": "REPLACE_WITH_UPLOAD_ID"
}
```

## 进度与恢复 · Status and recovery

`boluo_talk_status` · 使用生成时的编号。Use the creation key, not the upload key.

```json
{
  "requestKey": "example_audio_003"
}
```

| Status | 操作 | Next step |
| --- | --- | --- |
| `setup_required` | 打开设置页面补齐资料 | Open the setup page. |
| `awaiting_approval`, `requote_required` | 本人打开确认页核对报价 | Review the quote yourself on the approval page. |
| `queued`, `running`, `reconciling` | 按返回的等待时间查询 | Wait for `pollAfterSeconds` before checking again. |
| `succeeded` | 登录菠萝查看作品 | Sign in to view the result at `workUrl`. |
| `declined`, `expired`, `failed`, `unavailable`, `error` | 停止自动重试，查看原因 | Stop automatic retries and review the message. |

断线先查进度。重试原请求时保留原编号和原内容，避免重复扣费。不要把上传、审批或成片的私密链接贴到公开页面。

If disconnected, check status first. Retry an unchanged request with its original key. Keep upload, approval and result links private.
