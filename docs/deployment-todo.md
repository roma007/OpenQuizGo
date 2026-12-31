# 部署待办（OpenChronicleAtlas + OpenQuizGo）

> 服务器：`ecs-user@8.163.122.39`（华南3 广州 / ALinux 4 / 2C2G / 40G）
> 登录：**`ssh quizgo`**（走 Tailscale，推荐）；`ssh quizgo-pub` 仅在安全组放行当前出口 IP 时可用
> 域名：`openapp.asia`
> 线上版本：`1.0.30`（`VERSION` = tag = `.env APP_VERSION` = `/v1/meta`；080 TV 回归服务端模式，含迁移 00032）
> 最后更新：2026-11-15

---

## 一、已完成

| 项 | 状态 | 说明 |
|---|---|---|
| 服务器初始化 | ✅ | Docker 24.0.9 + Compose 2.26.1，镜像加速，4G swap，SSH 禁 root/密码 |
| Atlas 部署 | ✅ | 本地构建 → `/srv/atlas`，Nginx `:8081`，SPA 回退/gzip/缓存头/PWA 不缓存 |
| QuizGo 部署 | ✅ | 镜像 `openquizgo:local`，6 个服务（pg/redis/migrate/api/worker/web），43 表，最新迁移 `00031`（`goose_db_version` 共 32 行，含 version 0 的初始化行） |
| 精简配置 | ✅ | 去 Prometheus、PG/Redis 限内存、DB/Redis 不对宿主机发布、容器内存上限 |
| 密钥 | ✅ | `APP_ENV=prod` + 5 个强密钥，`/srv/quizgo/.env` 600 |
| 管理员 | ✅ | `admin` 账号已建（密码见首次部署记录，**建议立即修改**） |
| 数据库备份 | ✅ | systemd timer 每天 03:20，`/srv/backup/pg/`，保留 7 天，已做恢复演练 |
| 自动快照 | ✅ | 云盘每天 1 次，保留 7 天（购买时已开） |
| 安全组 | ✅ | **公网 22 已关闭**（2026-11-28 复核：仅 80/443、UDP 41641、ICMP 四条，无 22）、删 3389 |
| 远程访问 | ✅ | Tailscale：服务器 `100.65.110.80`、Mac `100.72.81.32`，**UDP 直连**，SSH 与页面都走内网 |
| Tailscale × 阿里云段冲突 | ✅ | `100.64.0.0/10`（仅 eth0）例外规则 + systemd timer 自愈（详见「五、已知问题 1」） |

---

## 二、待办

### 🔴 P0 — 需要你操作，越早越好

- [x] **安全组收紧**（控制台）✅ 2026-11-14 完成
  - 新增：`TCP 22` → `223.73.119.15/32`，**验证能连后再删**旧的 `0.0.0.0/0`
  - 删除：`TCP 3389`（Linux 不需要）
  - 新增：`TCP 80`、`TCP 443` → `0.0.0.0/0`（备案通过后要用）
  - ICMP：保留（便于排查）
  - ⚠️ 家庭宽带 IP 会变，变了用控制台 VNC 进去救，再改授权对象
  - 现状：当时 4 条（`22(限本机)` + `ICMP` + `80` + `443`）；加上 `UDP 41641` 后共 **5 条**
- [x] **新增 UDP 41641（Tailscale 直连）**（控制台）✅ 2026-11-14 完成
  - 规则：优先级 `1` / 允许 / **自定义 UDP** / `41641/41641` / `0.0.0.0/0` / `Tailscale 直连`
  - 验证（A/B 抓包）：发往 41641 的探测包 **5/5 到达服务器**；对照组 41642 **0/5**（被拦）
  - 注意：`tailscale netcheck` 显示的映射端口是随机的，那是 STUN 用临时端口，**不能**用来判断这条规则
  - 效果：两端可主动打洞，直连稳定，不会掉到 161ms 的洛杉矶中继
- [x] **删除安全组 `TCP 80/443`**（控制台，2026-11-14 与 Atlas 一致决定）✅ 2026-11-14 23:43 完成
  - 现状：安全组放行、80/443 无进程监听 = 「误开即违规」的保险丝被拆掉
  - 判据：删完从外网探 80/443 应变为超时（`exit 28`），不再是 RST（`exit 7`）
  - 实测：服务器自探 80/443 由 `7` 转 `28`；Mac 公网侧 80/443/8081 均超时；
    安全组现存 3 条（`22→223.73.119.15/32`、`UDP 41641`、`ICMP`）
  - 备案通过当天再加回，并同步改两边 `conf.d` 的 `listen` + `server_name` + 证书

### 🗓 定时复核 —— 2026-11-21（一周后）

> 目标：确认 Tailscale 稳定后，删掉公网 SSH 规则，彻底消除动态 IP 的隐患。

- [x] **决定是否删除 `TCP 22 → 223.73.119.15/32`** ✅ 2026-11-28 完成（规则已不存在）
  - **前置（2026-11-14 新增）**：先在阿里云控制台「远程连接 → VNC」实际登录一次成功，
    确认这条不依赖 22 与 Tailscale 的应急通道可用；成功后 journal 记
    「备案前应急入口 = 阿里云控制台 VNC」
  - 验证闭环：22 规则按源限流，从服务器自身发起测不出差异，必须从 `/32` 那一侧
    （如 Mac 当前出口）`nc -z 8.163.122.39 22`，或直接以控制台规则列表为准
  - 实测记录 **2026-11-14 04:31**：Mac 出口 IP 从 `223.73.119.15` 变成 `183.48.71.64`
    - `ssh quizgo` 正常，直连自动重建（`183.48.71.64:35685`），延迟约 15ms
    - `ssh quizgo-pub` 超时（安全组只放了旧 IP）
    - **结论：动态 IP 的影响已被 Tailscale 完全消除，那条公网 22 规则此刻已经形同虚设**
  - 删除前逐条确认（三条都满足才删）：
    ```bash
    # 1. 这周用 ssh quizgo 有没有失败过（自己回想）
    # 2. 服务器重启后 Tailscale 自动起来
    ssh quizgo 'systemctl is-enabled tailscaled; systemctl is-active tailscaled; uptime -p'
    # 3. 现在是直连不是中继
    ssh quizgo 'tailscale status | grep macbook'
    ```
  - 判定：`enabled` + `active` + 对方显示 `direct` → **可以删**
  - 任何一条不满足 → 再等一周，公网后路先留着
  - 删除后立刻验证：`ssh quizgo 'echo ok'` 仍通；`nc -z 8.163.122.39 22` 应超时
  - ⚠️ 删完若 Tailscale 也出问题，唯一入口是 **控制台 → 远程连接 → VNC**
  - **复核记录 2026-11-28（三条前置全部满足，可删）**
    - **VNC 应急入口已验证**：控制台「远程连接 → VNC」实际进入
      `iZ7xva1y27p057ookjs4b4 login:`（Alibaba Cloud Linux 4.8.6 / kernel 6.6.182-8.alnx4）；
      服务器侧 `aliyun.service` active、元数据 `100.100.100.200` 可达
    - `systemctl is-enabled tailscaled` = `enabled`，`is-active` = `active`；
      `uptime -p` = `up 2 weeks, 11 hours`（期间未重启，开机自启配置已确认）
    - `tailscale status` → `macbook-pro ... active; direct 113.119.175.228:24362`（**直连，非 relay**）
    - Mac 出口 IPv4 已变为 `113.119.175.228`；`curl telnet://8.163.122.39:22` → **exit 28 超时**，
      说明 `22 → 223.73.119.15/32` 对当前出口早已失效，规则形同虚设，删除无风险
    - 结论：**满足删除条件**；安全组按红线由人工在控制台删除，删后立即复验
      `ssh quizgo 'echo ok'` 与公网 22 超时
  - **收尾 2026-11-28**：控制台入方向实测只剩 4 条（`80`、`443`、`UDP 41641`、`ICMP`），
    **`TCP 22` 规则已不存在**（无需再删）。复验：`ssh quizgo 'echo ok'` → `ok`；
    `curl telnet://8.163.122.39:22` → `exit 28` 超时
  - **最终入口**：日常 `ssh quizgo`（Tailscale 直连），兜底「控制台 → 远程连接 → VNC」


### 🟡 P1 — 备案相关（当前进度：ICP 备案申请中）

- [ ] **ICP 备案提交并通过**（你，阿里云）
  - 网站名称：`开放应用记录`
  - 网站内容：仅勾「其他」
  - 网站语言：中文简体
  - 备注：已按关键词要求精简（不要写"新闻/出版/教育/医疗/文化/金融/销售/广告/付费/注册/发帖"）
  - 云服务：`ECS` → 实例 `8.163.122.39`
  - 流程：阿里云初审 1–2 天 → 工信部短信核验（24h 内）→ 管局 1–2 周
- [ ] **域名解析**（你，备案通过后）
  - `@`、`www`、`atlas`、`quiz` → A → `8.163.122.39`
- [x] **公安联网备案**（2026-11-24 提交，2026-11-26 审核通过）
  - 网站「开放应用记录」，`粤公网安备44011302006250号`，覆盖 `openapp.asia` + `www` / `atlas` / `quiz`
  - `beian.mps.gov.cn`；字段预填、材料清单与步骤见 [计划 088](plans/088-公安联网备案实施计划.md)
  - 先查阿里云「我的备案 → 已完成订单 → 详情 → 公安备案」有无**数据码**（有则自动带入主体与网站信息）
  - 通过后把公安备案号加到两站页脚（30 日内，逾期会被通报）

### 🟢 P2 — 备案通过后（086，进行中）

- [x] **证书就位**（Atlas 采购，2026-11-23）
  - `/srv/nginx/certs/{atlas,quiz}.openapp.asia.{pem,key}`，DigiCert DV，`600`、属主 `ecs-user`（目录 700）
  - **到期 2027-02-21 07:59 CST**（90 天）：到期前一个月在阿里云控制台重新申请并覆盖同名文件，
    然后 `docker exec quizgo-web-1 nginx -t && docker exec quizgo-web-1 nginx -s reload`
  - **排期（086 T12，已确认）**：Atlas 2026-11-24 回复选**方案 1 同名覆盖**、由 **Atlas 执行**（不改文件名/路径/conf）；
    `2027-01-15 前后` Atlas 申请并覆盖 → 我方 `nginx -t` + `reload` + 复验 → `02-14` 兜底复查。
    2026-12-31 复查：**剩 51 天**，公网 200；HSTS 已开，证书过期等于全站打不开
  - 复验清单见 `docs/plans/086-备案后HTTPS切换实施计划.md` 第 10 节
  - `status.sh` 的「TLS 证书」段会显示剩余天数（<14 天 ⏳）
- [x] **容器挂载证书**（`1.0.49`）：`/srv/nginx/certs:/etc/nginx/certs:ro`
- [x] **Nginx 切 80/443 + HTTPS**（`1.0.51` 已生效）
  - `atlas.conf`/`quiz.conf`：80 → 301 到 443；443 提供服务；`8081/8082` 原样保留
  - `00-default.conf`：裸域/未知 Host 的 80 兜底跳 `https://www.openapp.asia`（090 起）；443 未知 SNI `ssl_reject_handshake`
  - 管理面按用户决策 **公网可达**，靠「12 位口令 + `qz_auth` 10r/m + Go 侧 5 次锁定」三层防护
- [x] **后台页脚备案号**（`1.0.52`）：`粤ICP备2026058093号-2`，链 `https://beian.miit.gov.cn`
  - Atlas 静态站页脚由 Atlas 自己上线（已确认）
- [x] **安全组放开 TCP 80/443**（用户，2026-11-24 已开）
  - 已写 `/srv/ops/state/exposure.json`（80/443 allowed，8080-8082 blocked）
  - `status.sh` 公网自探 5/5 ✅；8080/8081/8082 公网仍全部超时
- [x] **公安联网备案**（2026-11-24 提交，2026-11-26 审核通过）
  - 个人主体 + 阿里云数据码绑定；交互服务「否」、管制物品「否」、前置许可不勾、语种中文简体
  - `粤公网安备44011302006250号`；管理端页脚已挂（图标 + 号码 + 查询链接）
- [x] **访问日志留存 ≥6 个月**（2026-11-26）：nginx `access_log` 改 `syslog:127.0.0.1:514`(local6)，
  宿主 rsyslog 落 `/var/log/nginx/access.log`，logrotate `daily / rotate 200 / compress`
  - 源文件：`deploy/nginx/{nginx.conf,rsyslog-nginx-access.conf,logrotate-quizgo-nginx}`
  - 宿主安装：`/etc/rsyslog.d/49-nginx-access.conf`、`/etc/logrotate.d/quizgo-nginx`（`deploy.sh` 不装这两处，换机需手工）
  - 实测连续轮转后新日志继续写入，`/var/log/messages` 无重复；真实客户端 IP 保留
- [x] **`www.atlas` / `www.quiz` DNS**：用户 2026-11-24 决定**不加**（只有 `www.openapp.asia` 有记录）。
      证书 SAN 与 `server_name` 保留 www，将来加解析即可用；当前 `https://www.<子域>` 解析失败属预期，不要当故障排查
- [x] **上线后全链路验证**（086 T8，2026-11-24）：公网侧全绿，详见 `docs/plans/086-…` 第 8 节
- [x] **HSTS**（086 T9，`1.0.56`）：2026-11-24 开启，`max-age=31536000`，不含 preload / includeSubDomains；
      实测 Atlas 首页/`sw.js`/`/assets/` 与 Quiz 首页/`/questions`/`/v1/meta` 六处均带
  - 坑：nginx 的 location 里一旦有 `add_header`，server 级的就不再继承，所以 `= /index.html`、`/assets/` 等都要单独写 HSTS
- [x] **客户端默认服务端切 `https://quiz.openapp.asia/`**（089，`1.0.67`）：家长端/TV 默认值已改，
      `dart analyze` 通过，TV debug/release 均出包（release 不再被 targetSdk 33 明文策略拦截）；**待装机验证**
- [x] **OpenApp 官网接入共享 nginx**（090，`1.0.71`）：`www.openapp.asia` 占位页上线，裸域 301 到 www，
      `http://<裸 IP>` 兜底也改跳官网；证书 `openapp.asia` 双 SAN（到期 2027-02-23）
  - 配置：`conf.d/www.conf` + `00-default.conf` 同步改；compose 挂 `/srv/www:ro`；`deploy.sh` 的 `nginxMd5` 扩到 4 项
  - 仍未做：`status.sh` 官网探测（T10）、正式站产物与 `/downloads/` 限速（T11）、HSTS 评估（T12）
  - 注意：公安备案审核期内只新增了 `server_name`，未改 DNS / 公网 IP / 端口
- [x] **Atlas 会员 API 反代**（091，`1.0.77`）：`atlas.conf` 的 443 与 8081 各加 `location /api/`、`/media/`
      → `127.0.0.1:8090`（`atlas-api.service`，仅回环监听）；不新增公网端口、不改证书
  - 上游请求：`/srv/ops/requests/2026-12-08-atlas-api-proxy.md`（Atlas 提出）
  - 验收（2026-12-08）：公网 `/api/health` 返回 JSON、`/media/*` 已到 atlas-api、8081 一致、atlas/quiz/官网三站均 200
- [ ] **APP 备案**（工信部 APP 备案 + 公安 APP 备案）：家长端/电视端上架应用商店前必须做，建议排 089

> 踩坑记录：`/srv/nginx/nginx.conf` 是单文件 bind 挂载，`rsync` 默认 rename 会换 inode，
> 容器仍读旧文件（表现为 `zero size shared memory zone`）。`deploy.sh` 已改 `--inplace`
> 并在同步后断言宿主/容器 md5 一致；历史上已错过一次的需要 `up -d --force-recreate web` 重绑。

### ⚪ P3 — 可选增强

- [ ] **OSS 异地备份**（需要 RAM 子账号 AccessKey，只授权单 bucket）
  - 每天把 `/srv/backup/pg/*.sql.gz` 上传，防止整盘/实例级故障
  - ⚠️ **只传 `*.sql.gz`，不要传 `env-*.bak`**：那是 `.env` 快照，含全部生产密钥。
    如果坚持要备份配置，先 `gpg`/`age` 加密再上传，或改存到 OSS 的独立加密 bucket
- [ ] **短信通道接入**（当前 `SMS_MODE=disabled`，家长端短信登录不可用）
  - 接阿里云短信 → 改 `.env` → 重启 api
- [x] **更新发布流程固化** ✅ 2026-11-14
  - 已实现：`scripts/deploy.sh`（备份 → 打 `openquizgo:rollback` → rsync → nginx/units →
    `docker compose build` → **构建成功后才写 `.env`** → `up -d`（migrate 先跑）→ 自检 → 共享面登记）
  - 参数：`--with-admin-web`、`--with-nginx`、`--with-units`、`--skip-backup`、`--skip-build`、
    `--ack-open`、`--dry-run`
  - 解决了版本真空期：提交 hook 升 `VERSION` 后，脚本自动写入 `.env APP_VERSION` 并重建容器
  - 仍待做：CI 构建镜像推 ACR，服务器只 pull（当前 2C2G 上全量构建实测 >13 分钟，预留 20 分钟）
  - ⚠️ `--skip-build` / `--skip-backup` 有硬保护：以服务器 `/srv/quizgo/.deployed-image`
    为基线，服务端代码/迁移有变化、工作区脏、或本机解析不到基线 commit 时直接 `exit 2`
  - ⚠️ 改 `deploy/nginx` 必须加 `--with-nginx`（会 `nginx -t` 通过后再 reload）；
    改 `deploy/systemd` 必须加 `--with-units`，否则会「发布成功但配置没生效」
  - 跨项目协作：发布前读 `/srv/ops/bin/inbox.sh quizgo`，有 open 请求直接 `exit 2`，
    确认无关才加 `--ack-open`；收尾自动覆盖 `/srv/ops/state/quizgo.json` 并追加 journal
  - ⚠️ 构建失败时 `.env` 保持上一版（版本写入在 build 成功之后）；`up -d` 失败时
    自动回写旧 `APP_VERSION`，两条路径都不会留下「报新版本、跑旧代码」
- [x] **清理构建缓存** ✅ 2026-11-14
  - 已执行 `docker builder prune -f`，回收 911.7MB，`docker system df` 里 Build Cache 归零
  - 同时删除了 `/srv/quizgo` 下已停止更新的陈旧副本 `bin`/`dist`/`parent`/`tv`/`android`（141M）
  - `openquizgo:local` 镜像本身 63MB，与构建缓存是不同口径
  - ⚠️ 缓存清空后**下次代码发布会全量编译**：实测 >13 分钟（swap 1.1G、load 到 8），
    发布窗口**预留 20 分钟**；构建期间 Atlas 不发布、不跑备份、不压测（2C2G 并发会互相拖慢甚至 OOM）
- [x] **Tailscale 加固**（见上方「定时复核 2026-11-21」）✅ 2026-11-28 完成
  - 已完成：UDP 41641 放行（A/B 抓包验证）、直连建立、延迟 18–24ms
  - 已完成：公网 `TCP 22` 规则不存在，公网侧 22 超时；VNC 应急通道已实测

---

## 三、常用命令

```bash
# SSH（走 Tailscale 内网，与公网 IP 无关）
ssh quizgo

# 或完整写法（等价，便于在别人的机器上临时用）
ssh -i ~/.ssh/gz-atlas-quizgo.pem ecs-user@100.65.110.80

# 页面直接用内网 IP 打开，不需要 SSH 隧道
# Atlas   http://100.65.110.80:8081
# 后台    http://100.65.110.80:8082

# Tailscale 状态（两端 IP、直连/中继）
tailscale status
/Applications/Tailscale.app/Contents/MacOS/Tailscale ip -4   # Mac 端
ssh quizgo 'tailscale ip -4; tailscale status | head -5'     # 服务器端

# 走公网 IP 的备用入口（动态 IP 变化后会失效）
ssh quizgo-pub

# 验证 UDP 41641 规则是否生效（A/B 对照：41641 应到达，41642 应被拦）
ssh quizgo 'sudo timeout 20 tcpdump -ni any -c 80 "udp and dst portrange 41640-41645"' &
sleep 4
python3 -c 'import socket as s;a=s.socket(2,2);[a.sendto(b"A"*77,("8.163.122.39",41641)) for _ in range(5)];b=s.socket(2,2);[b.sendto(b"B"*77,("8.163.122.39",41642)) for _ in range(5)]'
# 结果里应只有 length 77 且 dst 41641 的包，没有 41642

# 服务状态 / 日志
cd /srv/quizgo
docker compose ps
docker compose logs -f --tail=50 api

# 改管理员密码
docker compose run --rm --no-deps --entrypoint /app/admin api \
  passwd -username admin -password '新密码'

# 手动备份 / 看备份
sudo systemctl start quizgo-backup.service
ls -lh /srv/backup/pg/
sudo journalctl -u quizgo-backup.service -n 20 --no-pager

# 恢复
docker compose stop api worker
gunzip -c /srv/backup/pg/openquizgo-XXXX.sql.gz \
  | docker compose exec -T postgres psql -U openquizgo -d openquizgo
docker compose start api worker
```

---

## 四、端口与资源

| 服务 | 监听 | 对外可达性 | 内存上限 |
|---|---|---|---|
| nginx（Atlas + 后台/API） | `0.0.0.0:8081` / `8082`（host 网络） | 仅本机 + Tailscale 网段（`allow`/`deny`），公网安全组未放行 | 64m |
| quizgo api | `127.0.0.1:8080` | 仅宿主机（由 nginx 反代） | 256m |
| quizgo worker | 无 | — | 128m |
| postgres | 仅容器网络 | 容器内 | 512m |
| redis | 仅容器网络 | 容器内 | 128m |

> nginx 用 `network_mode: host`：经 docker-proxy 转发时源 IP 会被改写成 `172.19.0.1`，`allow/deny` 会误判；host 网络下日志和访问控制都拿到真实客户端 IP。
>
> 双重保护：备案前安全组只放行 22 / 41641(UDP) / ICMP（80/443 已删除，通过备案当天再加回）；
> 即使 8081/8082 被外面扫到，nginx 也会返回 403。

实测占用约 47MB，系统可用 1.1GB，磁盘使用 26%。

### 安全组入方向（目标状态）

| 协议 | 端口 | 授权对象 | 用途 | 状态 |
|---|---|---|---|---|
| 自定义 TCP | `22/22` | `223.73.119.15/32` | SSH（公网后路） | 临时保留，2026-11-21 复核 + VNC 验证后删 |
| 自定义 UDP | `41641/41641` | `0.0.0.0/0` | Tailscale 直连打洞 | ✅ 已开（A/B 抓包验证） |
| 自定义 TCP | `80/80` | `0.0.0.0/0` | HTTP（等备案） | ✅ 已删除（2026-11-14，备案通过当天加回） |
| 自定义 TCP | `443/443` | `0.0.0.0/0` | HTTPS（等备案） | ✅ 已删除（同上） |
| 全部 ICMP | `-1/-1` | `0.0.0.0/0` | ping 排查 | 已开 |

出方向保持默认全放行。`5432 / 6379 / 8080 / 8081 / 8082` 一律不放开。

### 备案前共享面收口（2026-11-14 与 Atlas 在 `/srv/ops` 达成一致）

请求文件：`/srv/ops/requests/2026-11-14-quizgo-to-atlas-pre-icp-hardening.md`

| 项 | 结论 | 归属 | 状态 |
|---|---|---|---|
| 1 安全组删 `TCP 80` / `TCP 443` | 同意 | 人工（控制台） | ✅ 已完成（23:43，自探已转 28） |
| 2 nginx 8081/8082 改绑 Tailscale IP | **撤回** | QuizGo | ❌ 不做（理由见下） |
| 3 备份 dump 收 `600`、目录收 `700` | 一致 | QuizGo | ✅ 已完成 |
| 4 安全组删 `TCP 22 → 223.73.119.15/32` | 同意，前置 VNC 验证 | 人工（控制台） | ⬜ 2026-11-21 后 |

**第 2 项撤回理由（双方各自实测复跑）**

- `bind 100.65.110.80` 成功、`bind 100.65.110.99` → `Errno 99 Cannot assign requested address`：
  `network_mode: host` 只保证「能绑宿主地址」，不保证「地址已存在」。
- `systemctl show docker.service -p After` 不含 `tailscaled`，`tailscaled` 的 `After` 也不含 `docker`
  → 重启后两者并发，web 只能靠 `restart: unless-stopped` 退避重试。
- 于是改绑会把「nginx 启动」绑在「tailscaled 注册完成」上，tailscaled 起不来时 8081/8082 一起挂
  （连 `127.0.0.1:8081` 自检也拿不到），是**新增**单点；想消除就得让 docker `After=tailscaled`，
  那会把 pg/api 也拖进来，单点更大。
- 收益侧：8081/8082 安全组本就未放行，nginx 还有 `allow 127.0.0.1 + 100.64.0.0/10; deny all` 兜 403，
  改绑只多藏一个「端口是否存在」。
- **重评时机**：备案通过、80/443 成为真实公网面之后，可把 8081/8082 降为仅 `127.0.0.1`
  （那时 Tailscale 不再承担任何 bind 依赖）。

**哨兵（替代第 2 项的可观测性）**

`/srv/ops/bin/status.sh` 新增「公网暴露自探」：从 ECS 自身 curl 自己的 EIP，
`80 / 443 / 8080 / 8081 / 8082` 期望全部 `exit 28`（超时 = 安全组已拦）。
当前 80/443 仍是 `exit 7`（RST = 安全组放行），删规则后应变 28；任何端口出现 `7` 即说明被误开。

**第 4 项的验证方法（双方约定）**

22 规则按源限流，从 ECS 自身发起时源地址不是那个 `/32`，删前删后都测不出差异。
因此闭环只能用两种方式之一：从 `/32` 那一侧（如 Mac 当前出口）`nc -z 8.163.122.39 22`，
或直接以控制台规则列表为准。删除前必须先实测一次控制台 VNC 能登录，
并在 journal 记「备案前应急入口 = 阿里云控制台 VNC」。

### 共享面收口：OpenApp 官网接入（2026-11-25）

| 项 | 结论 | 归属 | 状态 |
|---|---|---|---|
| `nginx.conf` 加 `limit_conn_zone www_dl:10m` | OpenApp 请求，供 `/downloads/` 按 IP 并发 2 | QuizGo | ✅ 已加 + reload（md5 `5d35d74c`） |
| `conf.d/www.conf` 下载限速、`/brand/` `/media/` 缓存 | OpenApp 线上已生效，仓库已对齐 | OpenApp 内容 / QuizGo 同步 | ✅ 已同步 |
| `CONTRACT.md` 纳入 OpenApp | 归属表、§2.2、§4、§8 已补 | 共同 | ✅ 已更新 |

请求文件：`/srv/ops/requests/2026-11-25-openapp-to-quizgo-download-zone.md`、
`/srv/ops/requests/2026-11-25-openapp-to-quizgo-contract-openapp.md`（均 `status: done`）。

---

## 五、已知问题（环境坑，别再重复排查）

### 1. Tailscale 与阿里云 `100.64.0.0/10` 冲突（DNS / 元数据 / 云安全中心 / 云备份 全挂）⚠️

**现象（2026-11-14 实际发生，两次短信告警）**

- 阿里云短信：**云安全中心客户端异常离线**
- 阿里云短信：**文件备份任务失败，备份点未生成**
- 服务器上 `curl https://任意域名` 全部失败，但 `curl https://223.5.5.5` 正常
- `getent hosts xxx` 解析失败
- `ping 100.100.100.200` 失败
- **抓包能看到 SYN-ACK 回来了**，但本机不会回应 ACK（对方连续重发三次）

**根因**

Tailscale 的防欺骗规则：

```
-A ts-input -s 100.64.0.0/10 ! -i tailscale0 -j DROP
```

从 `eth0` 进来、源地址在 `100.64.0.0/10` 的包**一律丢弃**。而阿里云这些服务都在该段内、且从 `eth0` 进来：

| 服务 | 地址 |
|---|---|
| 实例元数据 | `100.100.100.200` |
| 内网 DNS | `100.100.2.136` / `100.100.2.138` |
| 云安全中心 | `100.100.30.26` / `100.100.32.66` / `100.100.25.4` |
| 云备份 HBR | `100.100.0.28`（`hbr-vpc.<region>.aliyuncs.com`） |
| OSS 内网 | `100.115.33.x`（`oss-cn-<region>-internal.aliyuncs.com`） |

所以 DNS 响应、元数据响应、云盾心跳、备份数据流的返回包全在内核里被丢掉。
公网地址（如 `223.5.5.5`）不受影响，所以表现为「能 ping 外网但上不了网」。

> ⚠️ **踩过的坑**：第一版只放行 `100.100.0.0/16`，云盾恢复了，但**文件备份仍然失败**——
> 因为 OSS 内网用的是 `100.115.33.x`，不在 `/16` 里。最终改为放行整个 `100.64.0.0/10`。

**修复（已部署，无需再动）**

在 `ts-input` 链最前面插一条例外（只对默认路由网卡生效，`docker0` / `br-*` 仍受保护）：

```
-A ts-input -s 100.64.0.0/10 -i eth0 -j ACCEPT
```

持久化（仓库文件已同步）：

- `deploy/systemd/tailscale-aliyun-fix.service` → `ExecStart=/srv/quizgo/scripts/tailscale-aliyun-fix.sh`
- `deploy/systemd/tailscale-aliyun-fix.timer`（开机 30s 后 + 每 5 分钟检查，**tailscaled 重启后自动补回**，幂等）
- 不再复制到 `/usr/local/bin`：unit 直接指向仓库脚本，避免两份文件漂移（旧副本已删除）
- 安装/更新 unit：`scripts/deploy.sh --with-units`（内部 `daemon-reload` + `enable` + `restart`）
- 脚本会自动清理旧版 `100.100.0.0/16` 窄规则

**验证命令**

```bash
sudo iptables -S ts-input | grep "100.64.0.0/10 -i eth0"   # 应有且只有一条 ACCEPT
curl -s -o /dev/null -w "%{http_code}\n" http://100.100.100.200/latest/meta-data/   # 200
curl -s -o /dev/null -w "%{http_code}\n" https://oss-cn-guangzhou-internal.aliyuncs.com/   # 403=通
getent hosts hbr-vpc.cn-guangzhou.aliyuncs.com      # 能解析
sudo ss -tnp | grep -E "AliYunDun|hbrclient"        # 各有 ESTAB 连接
```

**注意事项**

- 只在「云厂商内网也用 `100.64.0.0/10`」的环境出现（阿里云、腾讯云等），Mac 端不受影响
- 这类问题**不要**在控制台点「重装云安全中心客户端」——重装也连不上，根因在网络层
- 云备份失败时同理：**不要**重装备份客户端，先按上面命令验证 OSS 内网是否可达
- 放行范围只限 `eth0`，`docker0` / `br-*` 上来自 `100.64/10` 的包仍被丢弃
- 环境里新出现 `100.64/10` 的内网服务不用再改规则，`/10` 已全部覆盖
- Tailscale 升级后若链名变化，脚本找不到 `ts-input` 会自动退出，不会报错刷日志

### 2. Tailscale「Launch Tailscale at login」开关报错（macOS 26.6.2 + Tailscale 1.104.7）

**现象**

```
Start on Login could not be set.
Enable Tailscale in the System Settings app ('General' -> 'Login Items').
```

**已确认原因**（2026-11-14 排查）

点开关时的系统日志：

```
Tailscale: (ServiceManagement) Service <private> status: 3
Tailscale: [Tailscale:General] Critical error: Could not find the launch daemon.
```

- `status: 3` = `SMAppService.Status.notFound`
- Tailscale 的登录启动依赖包里自带的特权守护进程 `tssentineld`
  （`Contents/Library/LaunchDaemons/io.tailscale.ipn.macsys.tssentineld.plist`）
- 这个 daemon 在本机注册失败，导致整个开关被拒绝
- 已在系统设置里手动添加的登录项与它**不是同一个对象**，所以加了也没用

**已排除的可能**：安装位置、代码签名、公证、包完整性、daemon plist 路径、
daemon 二进制、SIP、版本新旧（1.104.7 已是 stable 最新）——全部正常。

**当前解法**：用系统登录项代替（等价于开关打开）

```
系统设置 → 通用 → 登录项 → 登录时打开
  Tailscale → /Applications/Tailscale.app
```

已确认 BTM 记录：`Disposition: [enabled, allowed, notified]`。

**注意事项**

- Tailscale 设置里那个开关会**一直报错**，忽略，不影响开机自启
- **不要重复添加**登录项，会启动两次
- 撤销：登录项里选中 Tailscale → 点 `−`

**以后彻底修复**

| 时机 | 做法 |
|---|---|
| Tailscale 发新版 | 菜单栏 About 里更新，升级后开关大概率恢复 |
| 想立刻试 | `sudo sfltool resetbtm`（会清掉所有 App 的后台项授权，需重新批准，不建议） |
| 上报 | Tailscale GitHub issue，附 `status: 3 / Could not find the launch daemon / macOS 26.6.2` |

**验证开机自启是否生效**：重启后看菜单栏有没有 Tailscale 图标，或

```bash
pgrep -fl "Tailscale.app/Contents/MacOS/Tailscale"
```

### 3. 发布基线 `/srv/quizgo/.deployed-image`（不要删、不要提交）

`scripts/deploy.sh` 每次成功发布后写入两行：上次构建的 commit 与镜像 ID。
`--skip-build` / `--skip-backup` 靠它判断「代码有没有变」，没有它就会拒绝跳过类参数。

- 不要手工编辑或删除；删掉后下一次只能做完整发布
- 不要提交进仓库（已在 `deploy.sh` 的 rsync 排除项里）
- 内容形如：
  ```
  c2b09ae6ea65645dfbbc46334447ca4be1189440
  sha256:8bcb5c3136352e7acd28ffeed8cfa0b254b37982d5df2378a55c1c5c130e3938
  ```

### 4. `tailscale netcheck` 的端口不能用来判断 UDP 规则

netcheck 用临时端口做 STUN 探测，显示的映射端口永远是随机高位值（如 56881），
**不能**据此判断安全组里 `UDP 41641` 是否放行。正确方法是 A/B 抓包对照，
命令见「三、常用命令」。

### 5. 本机 `log` 命令要写全路径

zsh 里 `log` 是内置数学函数，直接写 `log show ...` 会报
`zsh:log: too many arguments`。查系统日志必须用 `/usr/bin/log`。
