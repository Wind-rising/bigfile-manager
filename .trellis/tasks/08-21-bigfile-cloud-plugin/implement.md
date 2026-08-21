# Implement — Obsidian 大文件云端托管

## Scope

- **阶段 1（本任务）**：Go CLI 核心（convert/sync/check/restore/link-rename/unlink/config/init）+ S3 adapter + 占位文件格式 + macOS 右键 Automator Service 生成。**CLI 层面完成全部验收标准。**
- **阶段 2（子任务，后续）**：Obsidian 适配插件（识别/双击/事件联动/设置面板）——依赖 CLI 的命令契约，CLI 先定型。
- **阶段 3（后续）**：GUI 配置可视化。

> 阶段 2 依赖阶段 1 的命令行契约；阶段 3 依赖配置格式定型。写进各自子任务 prd 的依赖节。

## Repository Layout

```
obsidian-bigfile/
├── cmd/bigfile/            # CLI 入口
├── internal/
│   ├── config/             # 配置读写、迁移
│   ├── storage/            # Storage 接口 + s3 adapter
│   ├── placeholder/        # 占位文件 解析/写入（含多主机 pools）
│   ├── core/               # convert/sync/check/restore/link/unlink/gc 流程
│   ├── index/              # manifest index 原子读写
│   ├── watch/              # FSEvents + lsof 占用检测（关闭检测）
│   └── rightclick/         # macOS .workflow 生成/卸载
├── obsidian-plugin/        # 阶段 2（后续子任务）
└── go.mod
```

## Ordered Checklist

1. **脚手架**：`go mod init`、`cmd/bigfile`、CLI 框架（cobra 或手写 flag）。
2. **config 包**：结构体、默认值、读写 `~/.config/bigfile/config.yaml`、`init` 向导（含 watch 配置）。
3. **placeholder 包**：`BIGFILE v1` 解析/序列化（多主机 pools）+ 单元测试（含坏文件/未知版本）。
4. **index 包**：manifest 原子读写。
5. **storage 接口 + S3Adapter**：Upload(multipart)/Download/Rename(server-side copy)/Delete/Stat/Exists；用 MinIO 本地模拟或真实 R2 做集成测试。
6. **core.convert（事务顺序 + 上传校验）**：大小检查 → 算上传前 md5 → 分片上传 → **上传后重算 md5 一致才继续** → 写 index(pending) → **原文件搬入池**（`pool_dir/<hash>` 随机 hash 平铺）→ 写占位（含 pools、命名空间 key）→ index(committed)。失败回滚到 committed 点，孤儿记入待清理。
7. **core.check**：md5 分块计算、状态判定（unchanged/dirty/lost/remote-changed/remote-missing/**conflict**，含 pools 存在性）。
8. **core.sync（冲突策略）**：比较 synced-at/最后修改时间，后写者覆盖；dirty 时以「来源目录hash/original-name」为对象名重传 + **成功后**更新占位 md5/etag/synced-at。
9. **core.restore/open**：按主机查 pools → 池文件存在 → 系统默认应用打开；不存在 → 下载到池临时文件校验后落位 → 打开（CLI 提供 `--progress json` 供插件轮询）。
10. **core.link-rename / unlink**：远程 rename（先 CopyObject 后改本地）/ 按 delete 策略删除（占位删除不影响池中文件）。
11. **core.gc**：孤儿清理 `--pool`/`--remote`/`--dry-run`。
12. **并发锁**：index 加 flock，convert/sync/check 互斥。
13. **watch 模块**：FSEvents 监听 pool_dir + `lsof` 占用探测（1–2s）→ 零占用 = 关闭 → 算 md5 → 按策略上传/标记。
14. **rightclick 包**：生成 `.workflow`（Info.plist + document.wflow）→ `~/Library/Services/` → `pbs -flush`；`uninstall`。
15. **CLI 退出码约定**：0/1/2。
16. **端到端验证**（见 Validation）。

## Validation

- `go build ./...`、`go vet ./...`
- `go test ./...`（placeholder、config、md5、index、watch、S3 集成）
- **集成**：起本地 MinIO → 配置指向 MinIO → 跑通 convert/check/sync/restore/link-rename/unlink/gc 全链路；验证原文件落池、占位含多主机 pools。
- **事务**：模拟 convert 中途失败（如搬移失败）→ 原文件不动、index 停在 pending/committed 正确、`gc --remote --dry-run` 能列出孤儿对象。
- **关闭检测**：`watch.enabled:true` 启动 watch → 用任意编辑器（如 vim/TextEdit）改池文件并关闭 → 探测到零占用 → 触发同步/标记。
- **右键**：`bigfile init` 后 Finder 里右键一个 >100MB 文件 → 「转换为托管文件」→ 验证上传 + 占位生成 + 原文件入池。
- **恢复/打开**：删池中文件 → 双击占位 → 文件从云端下载回池且 md5 一致；池中文件存在时双击直接打开。

## Risky / Rollback Points

- **S3 multipart**：大文件上传逻辑复杂 → 用 aws-sdk-go-v2 manager 封装，降低自研风险。
- **convert 原子性**：上传成功才动本地 → 任何失败保留原文件（核心安全属性，测试覆盖）。
- **池搬移**：`os.Rename` 同盘原子；跨盘先复制后删除。搬移失败 → 记录待清理云端对象供重试，原文件不动。
- **watch 占用探测**：`lsof` 依赖 macOS 自带工具；探测频率与 CPU 平衡（1–2s）。FSEvents 需监控目录存在。
- **.workflow 生成**：plist 手写易错 → 单元测试断言 plist 内容 + 一次人工右键验证。

## Follow-up Before task.py start

- [x] 用户确认全部设计点：原文件 → 本地大文件池；占位 → 原地；双击 → 自定义扩展
- [x] 漏洞 1–6 已逐条确认方案：多主机 pools / md5 同步后更新 / 事务+gc / 池清理 / Finder 仅系统层+Obsidian 内交互 / FSEvents+占用检测
- [x] 用户审阅 design.md + implement.md（「继续」「接受」）
- [ ] `task.py start` 前确保任务状态 in_progress 并已 review
