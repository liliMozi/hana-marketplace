---
name: market-self-check
description: Pre-submission self-check for Hana Global Market (liliMozi/hana-marketplace) extension authors and coding agents. Run before opening or updating an enrollment PR to catch packaging, v2 host-boundary, security, permission, README, and third-party license issues early.
---

# Hana 扩展市场投稿自检（Pre-Submission Self-Check）

> Pre-submission self-check checklist for `liliMozi/hana-marketplace`. Use it with your coding agent or manually before publishing a GitHub Release and opening an enrollment PR. This skill helps authors catch common issues early; passing it does not replace maintainer review.

## 适用时机

在向 `liliMozi/hana-marketplace` 提交新扩展登记或版本更新 PR 之前执行本检查。重点核对**打包产物、宿主 v2 边界、常规工程安全、权限最小化、README 披露与第三方许可**六个方面。

---

## 1. 打包与 PR 登记规范

- **市场仓库只改登记文件**：PR 仅修改 `registry.json` 与 `approvals.json`。不要手动编辑自动生成的 `index.v2.json` 或 `market-export.json`，不要把源码、ZIP 包或截图文件提交到市场仓库。
- **正式 Release 与资产命名**：
  - GitHub Release 必须是正式版（非 draft、非 prerelease）。
  - App / Connector / Role / Bundle / 表情包需上传匹配的 `<kind>-<id>-<version>.entry.json` 与 `<kind>-<id>-<version>.zip`。
  - Skill / Recipe 需上传 `<kind>-<id>.entry.json` 与内容寻址 ZIP。
  - `approvals.json` 中的 `tag` 指向该 Release，`sha256` 必须与 `.entry.json` 的 `archive.sha256` 完全一致。
- **ZIP 包安全与清洁**：
  - 包内不得包含路径穿越（`..`）、绝对路径或指向包目录之外的符号链接。
  - 清理无关或开发期文件：`.git/`、`_dev/`、`__pycache__/`、测试临时产物、`.map` source map，以及运行时未使用的冗余 SDK 拷贝。
- **本地同步校验**：提交前在市场仓库根目录运行只读校验，确认无报错：
  ```bash
  node scripts/extension-market-sync.mjs --registry registry.json --approvals approvals.json --previous index.v2.json --out index.v2.json --check
  node scripts/extension-market-sync.mjs --discover --registry registry.json --approvals approvals.json --previous index.v2.json
  ```

---

## 2. Hana v2 宿主边界与官方接口

- **禁止修改宿主文件与绕过隔离**：
  - 不得对宿主渲染层 HTML / JS / CSS 或宿主安装产物打补丁。
  - 不得通过清空 `NODE_OPTIONS`、覆写 `--permission` 参数或拉起无约束子进程来读写 `<HANA_HOME>` 或探测宿主目录。
  - 不得读取 `server-info.json`，不得窃取、透传或外发宿主服务令牌。
  - 不得静默写入用户全局 `<HANA_HOME>/skills/`、宿主配置或系统自启动项。
  - 不得使用已淘汰的 v1 插件目录结构或兼容写法。
- **优先使用官方 v2 扩展口子**：

| 常见需求 | 官方 v2 写法 / 能力 |
| --- | --- |
| 随 App 分发 Agent 技能 | 直接放在扩展包根目录 `skills/*.md` 或 `skills/<name>/SKILL.md`（无需写进 `manifest.json`，宿主装载后自动发现，卸载自动撤回） |
| 消息操作按钮 | `contributes.ui.messageActions` |
| 播放语音 / 音频 | `app/audio.play`（`ctx.audio.enqueue` / `stop`） |
| 输入栏状态图标 | `contributes.ui.inputStatus` |
| 输入栏面板 | `app/input.panels` |
| 麦克风与输入框写入 | `app/ui.microphone`、`app/session.composer-write`（`ctx.composer.insertText`） |
| 静态 Provider 声明 | `contributes.providers[]`（含 `capabilities.media` 与 `icon` 等字段，具体支持版本以宿主 `APPS.md` 与最新 SDK 为准） |
| 扩展自身页面与后端路由 | `contributes.cards`、`ctx.routes.register()` / `routes/` |

如所需扩展点宿主尚未开放，请勿通过补丁或绕过隔离来实现；可先收敛到现有官方能力，并关注 Hana 与 App SDK 的近期更新。

---

## 3. 常规工程安全

- **禁止执行不可信动态代码**：不得对外部输入或远端拉取的内容使用 `eval`、`new Function`、远端 `import()` 或 `node:vm` 执行脚本。
- **运行期下载校验**：如扩展在运行期下载本地模型、二进制可执行文件或脚本，须校验固定 SHA-256 摘要，避免无校验下载执行。
- **安全调用子进程**：优先使用参数数组调用 `execFile` / `spawn`，禁止将不可信输入拼进 `shell: true` 命令串；对允许调用的可执行文件与子命令做严格白名单限制。
- **本地辅助服务（如确需启动）**：
  - 仅绑定 `127.0.0.1`（不监听 `0.0.0.0`）。
  - 为每次会话生成随机鉴权令牌，校验请求来源与令牌。
  - 不返回 `Access-Control-Allow-Origin: *`。
  - 绝不对外转发或暴露宿主服务令牌。
- **隔离无头浏览器（如确需使用）**：
  - 保持浏览器沙箱开启，**不得传递 `--no-sandbox`**。
  - 完整拦截 SSRF 目标：禁止访问回环地址（`127.0.0.0/8`、`::1`、`localhost`）、链路本地地址（`169.254.0.0/16`、`fe80::/10`）、私网段（`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`、`fc00::/7`）、云元数据端点以及非 `http://` / `https://` 协议。
  - 提供用户可关闭的开关，并在 README 中明确说明用途。
- **保持 TLS 校验开启**：不得设置 `rejectUnauthorized: false` 或 `NODE_TLS_REJECT_UNAUTHORIZED=0`。
- **凭据卫生**：源码、测试夹具与配置示例中不得硬编码真实 API Key、令牌、私钥或账号密码；凭据须通过宿主凭据机制或用户配置读取。
- **工具只读语义一致**：声明 `readOnly: true` 的工具不得执行持久化写入或外部状态变更。

---

## 4. 权限与网络最小化

- **最小 `allowedHosts`**：只列出扩展实际需要访问的精确域名，尽量不用宽泛通配符；纯离线扩展保持为空数组或省略。
- **按需申请 `capabilities`**：移除不再使用的权限声明（尤其是 `app/process.spawn` 等高权限能力），并在 PR 正文的“权限与外部服务”栏逐项说明用途。

---

## 5. README 披露与第三方许可

- **快照与版本同步**：`approvals.json` 中的 `readme` 快照须与本次提交的 Release 功能、权限和版本保持一致；市场 README 不加载远端图片。
- **如实披露外部行为**：如扩展调用了非官方/社区第三方接口、会在本机下载较大模型、启动本地服务或无头浏览器，或将用户输入发送至外部服务，须在 README 中清楚写明。
- **第三方字体 / 素材 / 代码许可准确**：核对随包附带的字体、图标、音频、库文件的真实许可证，**切勿将商业许可或自定义许可的字体/素材误标为 SIL OFL / MIT 等开源协议**；保留对应的 `LICENSE` 与署名声明。
- **隐私与脱敏**：安装包与 PR 截图中不得包含未经授权的他人个人信息、私密照片/肖像、手机号、邮箱或令牌；上传截图前请先脱敏。

---

## 6. 自检报告输出模板

运行自检后，按以下三栏汇总结果并逐项附上文件路径与行号：

```markdown
### 市场投稿自检结果

- **通过**
  - [项] 简要说明
- **提交前需修复**
  - [项] `path/to/file:line` — 问题描述与改法
- **需在 README 与 PR 写明**
  - [项] 外部服务 / 权限 / 许可 / 运行期下载说明
```
