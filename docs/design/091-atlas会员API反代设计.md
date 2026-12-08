# 091-Atlas 会员 API 反代设计

| 项目 | 内容 |
| --- | --- |
| 编号 | 091 |
| 状态 | approved（按 Atlas 2026-12-08 请求与用户确认落地） |
| 作者 | AI |
| 创建日期 | 2026-12-08 |
| 最后更新 | 2026-12-08 |
| 对应计划 | [091-Atlas会员API反代实施计划](../plans/091-atlas会员API反代实施计划.md) |
| 上游请求 | `/srv/ops/requests/2026-12-08-atlas-api-proxy.md` |

## 1. 背景与目标

- Atlas 已上线会员 API（systemd `atlas-api.service`，仅监听 `127.0.0.1:8090`，SQLite 数据在
  `/srv/atlas-api/data`），不新增公网端口。
- `atlas.openapp.asia` 的 Web/桌面/移动端需要读取会员状态与签名音频，但共享 nginx 目前把
  `/api/*` 落到 SPA 的 `try_files … /index.html`，`curl https://atlas.openapp.asia/api/health`
  返回的是 HTML 而不是 JSON。
- 目标：
  1. `https://atlas.openapp.asia/api/*` 与 `/media/*` 反代到 `127.0.0.1:8090`，返回 Atlas API 的真实响应；
  2. 8081 tailnet 调试口提供同样两段，便于排障；
  3. 不新增公网端口、不改证书与 `server_name`，atlas 静态资源与 quiz 站不受影响；
  4. 配置源在 OpenQuizGo 仓库，经 `deploy.sh --with-nginx` 同步，避免下次发布回退。

## 2. 需求与验收标准

| 编号 | 需求 | 验收标准 |
| --- | --- | --- |
| R1 | 公网 API 可用 | `curl https://atlas.openapp.asia/api/health` 返回 JSON，HTTP 200，`Content-Type` 非 `text/html` |
| R2 | 签名媒体可用 | `/media/*` 经 443 返回 200/206，`Accept-Ranges`/`Content-Type` 来自 atlas-api，支持大文件与断点 |
| R3 | 调试口一致 | `http://quizgo-ecs:8081/api/health` 返回与 443 相同的 JSON |
| R4 | 静态站不回退 | `https://atlas.openapp.asia/`、`/assets/*`、`/sw.js` 行为与 HSTS 头不变 |
| R5 | 其它站点不受影响 | `https://quiz.openapp.asia/v1/meta`、`https://www.openapp.asia/` 仍 200 |
| R6 | 配置可被发布保留 | `deploy/nginx/conf.d/atlas.conf` 与请求内容一致，`state/quizgo.json` 的 `atlas.conf` md5 更新 |
| R7 | 不扩大暴露面 | 不新增 listen 端口；atlas-api 仍只监听 `127.0.0.1:8090` |

## 3. 方案对比与选型

| 方案 | 做法 | 优点 | 缺点 |
| --- | --- | --- | --- |
| A. 共享 nginx 反代（选中） | `atlas.conf` 加 `location /api/`、`/media/` → `127.0.0.1:8090` | 复用 TLS、限流、日志与运维脚本；零新增端口/进程；与 atlas 静态站同源，免 CORS | 共享面耦合，改配置需走 QuizGo 发布 |
| B. atlas-api 直接监听公网端口 | 改 `8090` 绑 `0.0.0.0` 并放开安全组 | 改动最小 | 新增公网端口，违反共享面红线；无 TLS，浏览器混合内容被拦 |
| C. 单独 nginx / 反向代理容器 | 为 atlas-api 另起一套 | 隔离 | 80/443 已被占用，证书与日志重复维护，2C2G 不划算 |

选 **A**：与 090（OpenApp 官网接入共享 nginx）同一模式，配置源统一在本仓库。

## 4. 总体方案

```
浏览器 / PWA / 桌面端
        │ https://atlas.openapp.asia
        ▼
共享 nginx（quizgo-web 容器，host 网络）
        ├─ /assets/ /icons/ /data/ /sw.js …  → root /srv/atlas（静态）
        ├─ /api/    → proxy_pass http://127.0.0.1:8090
        └─ /media/  → proxy_pass http://127.0.0.1:8090（关 buffering，长超时）
                         │
                         ▼
              atlas-api.service（node，127.0.0.1:8090）
```

- 8081 调试口同样加 `/api/`、`/media/`，仅 `127.0.0.1` 与 `100.64.0.0/10` 可访问。
- `proxy_pass` 不带 URI 部分，保留 `/api/…`、`/media/…` 原路径，atlas-api 无需改路由。
- `proxy_set_header Host $host` 保留原始域名，便于 atlas-api 做来源判断与日志。

## 5. 决策记录

| 编号 | 决策 | 理由 |
| --- | --- | --- |
| D1 | `/api/` 设 `client_max_body_size 1m` | 会员接口只有登录/查询等小请求，1m 足够且限制滥用 |
| D2 | `/media/` 关闭 `proxy_buffering`、`proxy_read_timeout 300s` | 签名音频/媒体可能较大或较慢，避免 nginx 先落盘再回传导致首字节延迟与超时 |
| D3 | 两段都放在 `location /` 之前 | nginx 前缀匹配取最长，位置不影响语义，但按「具体 → 兜底」排列便于阅读 |
| D4 | 不额外加 `add_header` | 443 server 级已有 HSTS / nosniff / Referrer-Policy，location 里不加 header 才能继承 |
| D5 | 不改 `00-default.conf`、`quiz.conf`、`www.conf` | 本次只服务 atlas 域名，避免扩大变更面 |

## 6. 配置与数据模型

无数据库变更。配置面：

| 文件 | 变更 |
| --- | --- |
| `deploy/nginx/conf.d/atlas.conf` | 443 与 8081 各新增 `location /api/`、`location /media/` |

服务器侧：`/srv/nginx/conf.d/atlas.conf` 由 `scripts/deploy.sh --with-nginx` 同步（先备份 `/srv/nginx.prev`，
`nginx -t` 通过后 reload，失败自动回滚）。atlas-api 本身不属于共享面，QuizGo 只做反代。

## 7. 非功能要求

- **可用性**：仅 `nginx -s reload`，不重启容器；`nginx -t` 失败不 reload。
- **性能**：反代走 loopback，无额外网络跳数；媒体关闭 buffering 降低内存占用（2C2G 敏感）。
- **安全**：不新增公网端口；atlas-api 仍只监听回环；调试口仍受 `allow/deny` 限制。
- **合规**：公安备案审核期内未改 DNS、公网 IP 与端口，仅新增 location。

## 8. 风险与对策

| 风险 | 影响 | 对策 |
| --- | --- | --- |
| atlas-api 未启动 / 崩溃 | `/api/` 返回 502 | 部署前确认 `systemctl is-active atlas-api` 与本地 `/api/health` 200；故障时 atlas 静态站不受影响 |
| 下次 `--with-nginx` 覆盖服务器配置 | 公网 API 再次变回 SPA | 配置已入本仓库；本次提交后随发布同步，state 登记新 md5 |
| `/media/` 大文件拖慢 nginx | 内存/连接占用 | `proxy_buffering off` + 300s 超时；按 IP 限流由 atlas-api 自行控制 |
| 与 `/data/` 等静态前缀冲突 | 请求走错分支 | 使用 `/media/` 独立前缀，未与现有静态目录重名 |
| 调试口误暴露 | 非 tailnet 可访问 | 保留 `allow 127.0.0.1; allow 100.64.0.0/10; deny all`；安全组未放行 8081 |

## 9. 未决问题

1. `/api/` 是否需要按 IP 限流（`limit_req`）——先观察 atlas-api 自身限流是否足够。
2. 媒体是否将来切到对象存储 + 签名 URL——由 Atlas 侧决定，本次不预埋。
3. `status.sh` 是否增加 `atlas.openapp.asia/api/health` 探测——待与 Atlas 协调后在服务器侧补。
