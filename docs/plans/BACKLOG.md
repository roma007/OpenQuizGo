# 轻量变更登记（BACKLOG）

按 `AGENTS.md` 铁律 2 的例外条款，免设计与计划的轻量变更在此登记一行。

| 日期 | 变更内容 | 类型 | 原因 | 执行人 |
| --- | --- | --- | --- | --- |
| 2026-11-02 | 建立项目规范、文档模板与对话归档脚本 | 规范/文档 | 落实项目铁律 | AI |
| 2026-11-04 | 修复 GitHub Actions：升级 Actions、固定 ubuntu-24.04、config 测试解耦环境 | CI/测试 | CI 红；root cause 为 APP_ENV=ci 时缺少 JWT_SECRET | AI |
| 2026-11-05 | 同步 009–022 新增接口到 OpenAPI 契约 | 文档 | 实现已先行、契约补档 | AI |
| 2026-11-05 | 新增 `scripts/auto-continue.sh` 与使用说明 | 工具/文档 | 10 分钟无人值守自动推进，不改变业务行为 | AI |
| 2026-11-06 | 退款时间戳截断到微秒 | 缺陷修复 | CI 中 PostgreSQL 微秒精度导致幂等退款断言失败（macOS 本地为微秒精度未复现） | AI |
| 2026-11-08 | tv-ci Gradle 下载 504 时切换镜像重试 | CI/构建 | 官方分发包重定向 GitHub Releases 返回 504；同时修正 bash -e 导致重试未执行 | AI |
| 2026-11-08 | 答题提示补充 90 秒自动答题与重播风险 | 文案/TV | 让用户提前知道不按 OK 的后果；TV 0.4.2 | AI |
| 2026-11-11 | iOS Info.plist 声明 `ITSAppUsesNonExemptEncryption=false` | 构建/上架 | App 仅使用 HTTPS/系统 Keychain 标准加密，避免每次上传被要求提供加密文稿 | AI |
| 2026-11-11 | 首页孩子卡片改为「身份信息 + 操作按钮」两行布局 | UI 优化 | 四个操作按钮挤压标题，iPhone 上副标题折行 | AI |
| 2026-11-12 | 新增铁律 3：每次提交自动升级版本 `1.0.X`（VERSION + git hook + bump 脚本） | 规范/工具 | 统一版本号，避免各端版本不一致 | AI |
| 2026-11-12 | 新增项目 Logo（`docs/brand/`，SVG + PNG + 规范说明），中心图形由播放三角改为亲子图形（大人 + 身前小孩） | 资源/文档 | 纯静态资源，不改变任何运行行为 | AI |
| 2026-11-12 | 移除 `docs/ROADMAP.md` 末尾残留的 `EOF` 文本 | 文档 | 历史编辑残留，无任何运行行为 | AI |
| 2026-11-12 | 家长端展示名统一为「电视时间管家」；关于页版本改为读取包信息 | UI/文案 | 原「OpenQuizGo 家长端」中英混杂且过长，桌面图标下显示不全 | AI |
| 2026-11-14 | 备份脚本加 `umask 077`、产物显式 `chmod 600`、目录 `700`，并收敛历史 0644 dump | 安全加固 | dump 含手机号与密码哈希，同机任何用户可读；与 Atlas 在 `/srv/ops` 达成一致（备案前共享面收口第 3 项） | AI |
| 2026-11-15 | 修复家长端规则页一直转圈：ApiClient 读令牌异常时未结束请求；规则读取加 15 秒兜底超时 | 缺陷修复 | iOS Keychain 偶发抛错会让 Future 永不完成，页面无限加载且服务端收不到请求 | AI |
| 2026-11-15 | 孩子规则页文案改为大白话（解锁时长→答对一次能看多久、加权门槛→答对多少分算通过等），新增顶部说明 | UI/文案 | 原术语只有研发看得懂，家长不知道每一项是什么意思 | AI |
| 2026-11-16 | 「趣味题最多几道」改为「每次最多几道趣味题」 | UI/文案 | 原文案没说明是每次答题还是每天，容易误解 | AI |
| 2026-11-16 | 家长端 debug manifest 允许明文 HTTP，用于平板模拟器连本机 mock 服务 | 开发环境 | 本机联调服务为 `http://10.0.2.2:8089`，targetSdk 34 默认禁止明文；仅 debug 生效 | AI |
| 2026-11-25 | `deploy/nginx/nginx.conf` 的 http 块新增 `limit_conn_zone $binary_remote_addr zone=www_dl:10m` | 配置/跨项目 | OpenApp 官网需按 IP 并发 2 限流（`/srv/ops/requests/2026-11-25-openapp-to-quizgo-download-zone.md`），zone 必须先于 `www.conf` 的 `limit_conn` 存在；仅新增未被本仓库引用的 zone，不改 quiz/atlas 行为 | AI |
| 2026-11-28 | `docs/deployment-todo.md` 补记 2026-11-21 定时复核结果并闭环：VNC 应急通道已验证、三条前置满足、安全组已无 `TCP 22` 规则、公网 22 实测超时 | 文档 | 复核留痕，不改变任何运行行为 | AI |
| 2026-11-25 | `deploy/nginx/conf.d/www.conf` 对齐 OpenApp 线上改动：`/downloads/` 大文件 `limit_rate_after 512k` + `limit_rate 200k`，`/brand/` `/media/` `expires 7d` | 配置/跨项目 | 该文件源在 OpenQuizGo 仓库，服务器上已由 OpenApp 修改并 reload；仓库不对齐会在下次 `--with-nginx` 回退成旧版本 | AI |

类型：错别字 / 注释 / 文档 / 无行为变化修改
