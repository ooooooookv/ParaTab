# ParaTab Privacy Policy / 隐私政策

Last updated: 2026-12-14

## English

ParaTab ("the extension") provides temporary, color-coded isolated browsing sessions within the current Chrome window.

### Data Handling & Storage
- **No remote servers or tracking:** ParaTab has no backend server and does not collect, log, transmit, sell, or share any personal data, browsing history, credentials, cookies, or web storage contents.
- **Local-only session state:** Temporary session metadata (tab IDs, color slots, hostnames visited in a ParaTab session) and session-scoped HTTP cookie rules are stored strictly in memory / Chrome's local `storage.session` and `declarativeNetRequest` session rules on your device.
- **Page storage partitioning:** For tabs created or inherited by ParaTab, client-side `localStorage`, `sessionStorage`, `document.cookie`, and `BroadcastChannel` are partitioned inside that tab's local session context. Ordinary Chrome tabs are left untouched.
- **Favicon rendering:** Colored session indicator dots are drawn locally on an `OffscreenCanvas` using Chrome's local `/_favicon/` cache (`favicon` permission), without making external requests for site icons.
- **Automatic cleanup:** When all tabs sharing a colored session are closed, the corresponding session metadata and network rules are removed from memory and Chrome's session rules.

### Permissions Usage
- `http://*/*` and `https://*/*`: Required to isolate HTTP/HTTPS cookies and client storage for user-initiated ParaTab sessions across arbitrary websites.
- `declarativeNetRequestWithHostAccess` & `webRequest`: Used solely to maintain per-tab cookie isolation rules, update session cookies from response headers, and retry initial top-level GET navigations when needed.
- `scripting`: Used to verify session initialization on ParaTab tabs and update the tab's favicon with its color dot.
- `storage` & `favicon`: Used for local session state (`chrome.storage.session`) and local cached site icons.

---

## 中文

ParaTab（以下简称“本扩展”）用于在当前 Chrome 浏览器窗口内创建按颜色区分的临时独立分身会话。

### 数据处理与存储
- **无远程服务器、无数据上传**：本扩展没有任何后端服务器，不收集、不统计、不上传、不出售或向任何第三方共享用户的账号凭据、Cookie、网页存储、浏览历史或个人隐私数据。
- **仅限本地会话态**：分身会话元数据（标签页 ID、颜色槽位、分身页访问过的主机名）及按标签限定的网络规则仅保存在本地浏览器内存、Chrome `storage.session` 与 `declarativeNetRequest` 会话规则中。
- **页面存储分区**：仅对由 ParaTab 创建或继承的标签页，在当前标签上下文中分区处理 `localStorage`、`sessionStorage`、`document.cookie` 与 `BroadcastChannel`；普通 Chrome 标签页不受影响。
- **图标绘制**：标签页图标左上角的彩色圆点通过 Chrome 本地 `/_favicon/` 缓存与 `OffscreenCanvas` 在本地合成，不会向网站发起额外图标请求。
- **自动清理**：当同一颜色分身会话的所有标签页关闭后，对应的会话状态与网络规则会自动清理。
