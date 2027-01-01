# Codespaces 本地游戏连接故障修复

## 现象

游戏页面能打开，但显示“连接丢失”，点击开始游戏没有响应。浏览器控制台同时出现：

- 到 `softbear.com/api/auth/session.json` 的请求被 CORS 拒绝。
- WebSocket 连接到 `wss://<codespace>-8443.app.github.dev:8009/ws` 超时。

## 原因

本地服务为每个 Local Server ID 生成 `8000 + ID` 的 WebSocket 端口（例如 `Local/9` 对应 `8009`）。普通本地浏览器直接访问服务器端口时可以使用该地址；Codespaces 则通过 `https://<codespace>-<转发端口>.app.github.dev` 代理端口。客户端原样拼出的 `:8009` 绕过了 Codespaces 的代理，因此 WebSocket 无法连接。

此外，服务端会校验 WebSocket 的 `Origin`。Codespaces 的 `app.github.dev` 域名不属于游戏生产域名 `mk48.io`，所以即使只改连接地址，握手仍会被服务端拒绝。

`softbear.com` 的 CORS 错误来自生产登录/会话 API 不接受临时 Codespaces 来源；它影响登录会话恢复，但不是匿名游戏连接失败的原因。

## 修复

- 在 `client/index.html` 和 `client/index.dev.html` 中仅针对 `*.app.github.dev`，将同主机 `/ws` WebSocket URL 上的显式本地端口替换为当前页面端口。Codespaces 随后通过已转发的 HTTPS 端口代理 WebSocket。
- Codespaces 独立运行时通过游戏 WebSocket 协议在当前房间内本机广播聊天，不再依赖远端聊天服务；限制消息长度、频率并保留最近消息。
- 本地聊天成功发送非空消息后让输入框失焦，避免移动端输入法持续弹出。
- 在 `common/src/lib.rs` 中，若构建环境提供 `GITHUB_CODESPACES_PORT_FORWARDING_DOMAIN`，服务端就允许该 Codespaces 来源；其他构建环境仍使用 `mk48.io`。
- WebSocket 兼容代码只对 Codespaces 域名生效，不改变正常生产域名的连接方式。
- 公开房间的真人玩家从 0 分开始；临时/命名私房的真人玩家分数保持在可解锁最高级船只的门槛，机器人分数逻辑不变。

## 重建和启动

正式构建并直接启动：

```sh
make -C client release
cargo build --manifest-path server/Cargo.toml --release --target x86_64-unknown-linux-musl
cd server
./target/x86_64-unknown-linux-musl/release/server \
  --client-authenticate-burst 999999 \
  --http-bandwidth-limit 99999999
```

在 Codespaces 中打开已转发的 HTTPS 游戏页面。修改后需要强制刷新页面以重新加载客户端；Release 服务将客户端资源嵌入服务端，因此客户端变更后也要重新构建并重启服务。转发端口保持私有。

## 验证

- `make -C client release` 和 musl Release 服务端构建成功。
- Release 服务重启后，`/` 和 `/system.json` 均通过 HTTPS 返回 `200`。
- 使用当前 Codespaces `Origin` 对 `/ws` 发起握手，服务端返回 `101 Switching Protocols`。
- Release WASM 包含 Codespaces 本地聊天界面；HTML 不再注入远端 `enableChat`。
- 尝试运行服务端定向单元测试，但测试目标因既有测试夹具中的 API/导入不匹配而无法编译，相关测试未执行。
- `git diff --check` 通过。

## 登录限制

Codespaces 来源仍不能通过 `softbear.com` 的生产 CORS 校验，因此本地预览中的账号登录/会话恢复可能继续在控制台报错；本地游戏和本地聊天不依赖该会话或远端聊天中继。
