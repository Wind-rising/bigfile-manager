# Obsidian 大文件云端托管插件

## Goal

解决大型文件（视频、PDF、归档等）占用本地空间的问题：大文件上传云端，本地只留轻量占位文件；本地文件的重命名、删除等操作按用户设定的规则与云端联动。**核心是文件管理，Obsidian 只是其中一个触发/交互场景。**

用户交互主入口是**文件右键菜单**（Finder/资源管理器），CLI 是配置与执行引擎，GUI 仅做配置可视化（后续）。

## Background

- 绿地项目，仓库目前无任何插件代码（仅 Trellis/编辑器脚手架）。
- 用户为 macOS（darwin）用户；CLI 核心需跨平台，右键集成按平台分别实现。

## Confirmed Decisions

1. **核心形态**：独立 **CLI**（Go，见决策 9）。Obsidian 适配插件 = 自动化层；GUI = 配置可视化（后续包壳）。
2. **云存储**：**S3 兼容 API** 为第一版唯一适配器（AWS S3 / Cloudflare R2 / 阿里云 OSS / 腾讯云 COS / MinIO）。设计留 adapter 接口，后续扩展 WebDAV。
3. **右键集成（已查证可实现）**：
   - macOS v1：**Automator Service（.workflow）**——一个 plist bundle，无需 Xcode/签名，运行 shell 脚本把选中文件路径传给 CLI；出现在 Finder 右键 → Quick Actions/Services。可由安装脚本/CLI 自动生成。
   - macOS 后续：**Tahoe Action（.action，macOS 26+）**，Apple 原生、全 Finder 生效，需 Xcode+Swift+签名。
   - Windows：注册表右键菜单项（HKCU\Software\Classes\*\shell\...），直接可行。
   - 不用 Finder Sync（仅限登记文件夹，且是给状态徽标用的，不适合通用右键）。
4. **本地操作联动语义**：
   - 移动 → **不处理**（远程不跟随路径变化）。
   - 重命名 → **远程对象跟随重命名**（Obsidian 插件监听 rename → 调 CLI 更新映射；CLI 也可手动 check 发现）。
   - 复制 → **不处理**；新副本是否上云由用户对该副本右键决定。
   - 删除 → 询问是否保留云端；CLI 可配置「是否删除远程」+「是否询问」。
5. **同步时机**：
   - CLI 侧：**手动同步**；提供 check/status 命令做手动检查。
   - Obsidian 插件侧：配置「自动 or 手动」；自动模式下可配置「**只检测**（提醒）」还是「**直接同步**」。
6. **占位文件**：**自定义格式**（非 .md/JSON 通用格式），由本插件定义。
7. **检测范围**：Obsidian 插件只检测**当前 vault 文件夹**；CLI **不自动检测**，按需触发。
8. **CLI 技术栈：Go**。理由：单静态二进制易分发/易挂右键、aws-sdk-go-v2 成熟、跨平台（macOS/Windows）、后续包 GUI 方便。
9. **凭据存储**：待设计（keychain / 配置文件）。

## Requirements

### R1 右键转换（CLI convert）
- [x] 用户对文件/文件夹右键 → 「转换为托管文件」→ CLI 上传到 S3 → **原文件搬入本地大文件池**（`~/BigFiles/<hash>` 随机 hash 平铺，目录可配置）→ 原位置生成占位文件。
- [x] 文件超过用户设定阈值才走此流程；阈值用户可配置（默认值待定）。
- [x] 上传用 S3 兼容 API；支持断点/分片（大文件）。

### R2 占位文件（自定义格式）
- [x] 记录：远程对象 key、S3 bucket/endpoint 引用、**多主机池路径映射（pool-host/pool-path 成对多条）**、源文件 md5、大小、原文件名、时间戳等元信息。
- [x] **占位文件永远只是占位文件**：双击时按当前主机名查 pools → 池中源文件存在 → 直接打开；不存在/未命中 → 从云端下载回池再打开。
- [x] **md5 只在 `sync` 成功后更新**，不随本地改动自动变；本地改动（池中 md5 变化）→ 提醒「文件已更新」。
- [x] 池中源文件丢失/被删时，**双击占位文件**可从云端下载恢复。
- [x] 占位文件是独立文件，Obsidian 插件能识别它并接管双击/操作。
- [x] 占位文件图标 = 源文件类型图标；未下载时叠加下载标识；下载有进度、双击暂停/继续、右键取消删除。

### R3 重命名联动
- [x] 本地占位文件被重命名 → 远程对象 key 跟随重命名（`original-name` 更新，pools 不变）。
- [x] Obsidian 插件监听 vault rename 事件自动触发；CLI 提供手动 check 兜底。

### R4 删除联动
- [x] 删除占位文件时：询问是否保留云端副本；按 CLI 配置决定是否删除远程对象、是否弹询问。
- [x] 可配置项：`delete.remote`（是否删远程）+ `delete.ask`（是否询问）。
- [x] **占位删除 ≠ 池文件删除 ≠ 云端删除**；池中无引用文件由 `bigfile gc --pool` 清理。

### R5 同步与关闭检测
- [x] CLI：手动 `sync <占位文件>` 上传**池中源文件**的改动（以占位文件名为对象名 + 来源目录 hash 前缀）；`check/status` 检查 md5 与远程是否一致。
- [x] Obsidian 插件：设置「自动/手动」；自动模式下「只检测」或「直接同步」二选一（用户配置）。
- [x] **冲突策略（后写者覆盖）**：`sync` 前比较 synced-at/最后修改时间，时间戳新者胜；无法判定时提示用户。
- [x] **上传稳定性**：convert 上传前算 md5 → 上传后重算 → 两次一致才提交（防止上传途中文件被修改）。
- [x] **关闭检测（可选 watch）**：`watch.enabled:true` 时常驻监听池目录（FSEvents）→ 内容变化后用 `lsof` 占用探测，**零占用 = 文件被关闭的确定性信号** → 算 md5 → 按策略同步。覆盖任意系统 App 编辑。

### R6 Obsidian 适配插件
- [x] 只作用于当前 vault 文件夹；不自动监测 vault 外。
- [x] 把「用户手动跑 CLI」自动化：文件进 vault 且超阈值 → 自动转换（替代手动右键）。
- [x] 识别占位文件（自定义格式）、双击下载/打开（池文件用系统默认应用打开，`shell.openPath`）、进度/暂停/取消、改动提醒、重命名/删除联动。

### R7 事务与清理
- [x] convert/rename/restore 采用**顺序提交 + 补偿**（上传成功才搬池、搬池成功才写占位）；失败残留孤儿由 `bigfile gc` 清理（`--pool` / `--remote` / `--dry-run`）。

### R7 配置与 GUI（后续）
- [x] GUI 只是把 CLI 配置可视化（后续版本）。
- [x] 配置项：云存储凭据/endpoint/bucket、阈值、删除策略、同步模式。

## Acceptance Criteria

- [ ] 右键一个 > 阈值的大文件 →「转换为托管文件」→ 上传成功、原文件搬入池（`~/BigFiles/<hash>`）、原位置生成占位文件；任一步失败原文件不动。
- [ ] 占位文件含正确 md5 + 多主机 pools；`sync` 后 md5 更新；池中文件改动后 `check` 能识别差异（dirty）并提醒。
- [ ] 双击占位文件：按当前主机名查 pools → 池中源文件存在 → 直接打开它；不存在 → 从云端下载回池后打开。
- [ ] 重命名占位文件 → 远程对象跟随重命名（Obsidian 内与 CLI check 两条路径都验证）。
- [ ] 删除占位文件 → 按配置询问并决定是否删除远程；池中文件不受影响；`gc --pool --dry-run` 能列出无引用池文件。
- [ ] Obsidian 内拖入大文件（超阈值）→ 自动转换流程触发。
- [ ] `watch.enabled:true` 时：在任意 App 编辑池文件并关闭 → 探测到零占用 → 按策略同步（或标记 dirty 提醒）。
- [ ] CLI 跨 macOS 运行；Finder 右键菜单可用（.workflow 生成 + `pbs -flush` 后生效）。

## Open Questions

无阻塞问题。

已解决：阈值默认 **100MB**（可配置）；占位文件结构 → design.md `BIGFILE v1`；原文件处置 → 搬入本地大文件池；凭据存储 → keychain 优先、配置文件回退（design.md）。

## Notes

- 设计需覆盖：CLI 命令集、占位文件 schema、Obsidian 插件识别/交互、右键安装脚本、S3 adapter 接口。
- Lightweight tasks can remain PRD-only. This task is **complex** → needs `design.md` + `implement.md` before `task.py start`.
