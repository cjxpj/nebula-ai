# ai_chat

面板事件（聊天）：同步单轮对话：追加用户消息与草稿后调用当前模型，把回复（或错误文本）写回最后一条 assistant 消息，然后返回 `{status:'ok', session, usage}`。

- 请求字段：`session_id`、`message`、`images`、`context`、`stream_id`；没有 `session_id` 且带 `system` / `messages` 时走一次性对话。
- 未启用或未配置模型时，回复写为 `（未配置模型）`，不会发起网络请求。
- 走带工具循环的路径：模型可调用 `read_dic` / `save_dic` / `check_dic` / `test_dic` / `lint_dic` 等工具，最多 8 轮往返；流式推送 `ai_stream_*` / `ai_tool_approval` / `ai_stream_compacted`。
- 写入权限由会话 `permission_mode` 决定：`auto` 仅允许写编辑器已打开的文件，`full` 允许写 `pkg/`、`start/`、`private/`、`dev/`，`manual` 每次写入都弹窗审批。审批期间可通过 `cancel_ai_chat` 中断。
