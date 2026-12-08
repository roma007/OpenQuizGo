# 091-Atlas 会员 API 反代实施计划

| 项目 | 内容 |
| --- | --- |
| 编号 | 091 |
| 状态 | done |
| 负责人 | AI |
| 创建日期 | 2026-12-08 |
| 最后更新 | 2026-12-08 |
| 对应设计 | [091-Atlas会员API反代设计](../design/091-atlas会员API反代设计.md) |
| 上游请求 | `/srv/ops/requests/2026-12-08-atlas-api-proxy.md` |

## 1. 目标与范围

- 目标：`https://atlas.openapp.asia/api/*`、`/media/*` 反代到 `127.0.0.1:8090`，8081 调试口同步；
  atlas 静态站、quiz、官网三站不受影响，不新增端口。
- 范围：`deploy/nginx/conf.d/atlas.conf`、设计/计划/ROADMAP/README/部署待办文档、
  `/srv/ops` 请求回复与 journal。
- 不含：atlas-api 代码与数据、DNS、证书、安全组、限流策略。

## 2. 任务拆分

| 序号 | 任务 | 依赖 | 验收标准 | 状态 |
| --- | --- | --- | --- | --- |
| T1 | 确认 atlas-api 就绪 | — | `systemctl is-active atlas-api` = active，`127.0.0.1:8090/api/health` = 200 | done（2026-12-08） |
| T2 | 更新 `deploy/nginx/conf.d/atlas.conf` | T1 | 443 与 8081 各含 `/api/`、`/media/`；与请求代码块逐字一致 | done（2026-12-08） |
| T3 | 补设计/计划文档 | T2 | 091 设计与计划入库，状态与实施一致 | done（2026-12-08） |
| T4 | 提交并升级版本 | T2/T3 | pre-commit 自动 `1.0.X` 自增；`VERSION` 与 tag 一致 | done（见本次提交） |
| T5 | `deploy.sh --with-nginx --skip-build` 同步并 reload | T4 | `/srv/nginx.prev` 已备份；`nginx -t` 通过；reload 成功 | done（2026-12-08 16:42） |
| T6 | 线上验收（R1–R5） | T5 | 公网 `/api/health` JSON、`/media/` 可达、8081 一致、三站 200、HSTS 仍在 | done（2026-12-08） |
| T7 | 回复 `/srv/ops` 请求并记 journal | T6 | 请求 `status: done` + `## 回复`；journal 一行 | done（2026-12-08） |
| T8 | 文档回填（ROADMAP/README/部署待办） | T6 | 三处记录与线上一致 | done（本次提交） |

## 3. 依赖与顺序

T1 → T2 → T3 → T4 → T5 → T6 → T7 → T8。T5 失败时按第 6 节回滚，不得手工改服务器配置。

## 4. 实施命令

```bash
# 提交（pre-commit 自动升级 VERSION）
git add deploy/nginx/conf.d/atlas.conf docs/design/091-*.md docs/plans/091-*.md docs/ROADMAP.md docs/README.md docs/deployment-todo.md
git commit -m "feat(091): atlas.conf 增加 /api 与 /media 反代到 atlas-api"

# 发布：只改 nginx，不重建镜像；--ack-open 因为本次就是处理 inbox 请求
scripts/deploy.sh --with-nginx --skip-build --ack-open

# 验收
curl -s https://atlas.openapp.asia/api/health
curl -sI https://atlas.openapp.asia/media/<已知文件>
curl -s http://quizgo-ecs:8081/api/health
curl -s -o /dev/null -w '%{http_code}\n' https://quiz.openapp.asia/v1/meta
```

## 5. 验证记录

| 检查 | 结果 |
| --- | --- |
| `atlas-api` 状态 | active，`127.0.0.1:8090` LISTEN，本地 `/api/health` 200 |
| 仓库配置 vs 请求 | `diff` 无差异 |
| `nginx -t` | 通过 |
| 公网 `/api/health` | HTTP/2 200，`{"ok":true,"service":"atlas-api",…,"media":"local"}`，`content-type: application/json` |
| 8081 调试口 | 同一 JSON，与 443 一致 |
| atlas 静态站 / quiz / 官网 | 均 200；atlas 首页 HSTS 仍在；`/media/nope.txt` 由 atlas-api 返回 JSON 400（不再落到 SPA） |
| state 登记 | `state/quizgo.json` 的 `conf.d/atlas.conf` md5 = `fe932e57…`，与仓库/服务器一致 |

## 6. 回滚方案

1. `deploy.sh --with-nginx` 已自动备份 `/srv/nginx.prev`，回滚：
   `ssh quizgo 'sudo rsync -a --inplace --delete /srv/nginx.prev/ /srv/nginx/ && cd /srv/quizgo && docker compose exec -T web nginx -t && docker compose exec -T web nginx -s reload'`
2. 或从仓库去掉两段 `location` 后重新 `--with-nginx`（推荐，保证仓库与线上一致）。
3. 回滚只影响 `/api/`、`/media/`，atlas 静态站与 quiz 不受影响；不涉及数据库与镜像。

## 7. 里程碑

| 里程碑 | 任务 | 验收 | 计划时间 | 实际 |
| --- | --- | --- | --- | --- |
| M1 配置入库 | T1–T4 | diff 一致、提交完成 | 2026-12-08 | 2026-12-08 |
| M2 线上生效 | T5–T6 | 公网 API JSON、三站正常 | 2026-12-08 | 2026-12-08 |
| M3 协作闭环 | T7–T8 | 请求 done、文档回填 | 2026-12-08 | 2026-12-08 |

## 8. 偏差与决策

- 按请求原样落地，未额外加限流与缓存头（见设计 D1–D5）。
- 本次只改 nginx，使用 `--skip-build`；`deploy.sh` 仍会 `--force-recreate api worker` 以对齐 `APP_VERSION`。
