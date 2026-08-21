# Design — Obsidian 大文件云端托管

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│  交互层                                                       │
│  · Finder 右键 → Automator Service (.workflow)                │
│  · Obsidian 适配插件（当前 vault 内自动化 + 占位文件交互）        │
│  · GUI（后续，配置可视化）                                      │
├──────────────────────────────────────────────────────────────┤
│  核心：bigfile CLI（Go，单静态二进制）                          │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  Commands: convert / sync / check / restore / link      │  │
│  │           / config / init                               │  │
│  ├────────────────────────────────────────────────────────┤  │
│  │  Core:    Placeholder store, Manifest index,            │  │
│  │           Change detection (md5), Sync engine           │  │
│  ├────────────────────────────────────────────────────────┤  │
│  │  Storage Adapter 接口:                                   │  │
│  │   · S3Adapter (v1)   — AWS/R2/OSS/COS/MinIO             │  │
│  │   · (future) WebDAVAdapter                              │  │
│  └────────────────────────────────────────────────────────┘  │
├──────────────────────────────────────────────────────────────┤
│  Config: ~/.config/bigfile/config.{yaml,json}                │
│  Index:   ~/.local/state/bigfile/index.json                  │
│  凭据:    优先 keychain（macOS），回退配置文件                 │
└──────────────────────────────────────────────────────────────┘
```

### 分层职责

- **CLI = 唯一真源**。所有状态（占位文件、映射、md5）由 CLI 读写；Obsidian 插件和右键都只是调用 CLI 的入口。GUI 后续复用同一核心。
- **Obsidian 插件**不做任何文件上传/下载逻辑，只做：识别占位文件、监听 vault 事件、调 CLI、展示结果。
- **右键 Service** 只做一件事：把选中的文件路径作为参数传给 CLI `convert`（或 `sync`）。

## Placeholder File Format（自定义 schema）

占位文件是**普通文件**（可放入 vault 或任意目录），文件名形如 `原文件名.bigfile`，内容为 UTF-8 文本：

```text
BIGFILE v1
bucket=my-vault-bucket
key=a1b2c3d4/movie.mp4        # 前缀=占位目录hash，防跨目录同名冲突
size=2147483648
md5=<pool-file-md5-hex>
original-name=movie.mp4
created-at=2026-08-21T10:00:00Z
synced-at=2026-08-21T10:00:00Z
remote-etag=xxxxxxxx
pool-host=MacBook-Pro-张三
pool-path=/Users/zhangsan/BigFiles/ab12cd34ef56
pool-host=iMac
pool-path=/Volumes/iMac-2/BigFiles/ab12cd34ef56
```

- 首行 `BIGFILE v1` 是魔数，Obsidian 插件据此识别（`vault.getFiles()` 扫描内容前缀或扩展名）。
- `md5` 是**最后一次同步时池中源文件的 md5**，**只在 `sync` 成功后更新**，绝不随本地改动自动变（否则比较失效）。本地改动 → 重算池中文件 md5 → 与记录比对 → 不一致即「有改动」。
- `key` 是 S3 对象键，**带来源命名空间前缀**：`key = <占位文件所在目录路径的hash>/<original-name>`，避免不同 vault/目录的同名文件云端冲突。重命名联动 = 改 `original-name` 部分并移动远程对象（前缀不变）。
- **多主机池路径映射**（`pool-host` / `pool-path` 成对，可多条）：双击时按当前主机名（`hostname`）查匹配的 `pool-path` → 文件存在则直接打开；未命中或文件不存在 → 走云端下载回当前机器池。跨机器/重装系统路径失效 → 自动降级为下载，不报错。
- 未来兼容：`BIGFILE v2` 可加字段；解析器按版本号分派。

### 占位文件存放位置
- 占位文件**原地生成**：`movie.mp4` → `movie.mp4.bigfile`（同目录）。
- 原文件本体**搬入本地大文件池**（见下），不再留在原位置。

### 本地大文件池（Local Big-File Pool）
- 一个集中目录（如 `~/BigFiles/`，可配置），存放所有被转换的原文件本体。
- **组织方式：按随机 hash 命名，平铺，无子目录**。例：`~/BigFiles/ab12cd34ef56...`（无扩展名，或保留扩展名）。
- 占位文件永远只是占位文件：
  - 池中源文件存在时 → **双击占位直接打开池中源文件**。
  - 池中源文件不存在（丢失/被清）→ **双击占位从云端下载回池，再打开**。
- **源文件 = 池中文件**。本地内容修改发生在池中文件上；`sync` 提交的就是池中文件，上传时使用**占位文件的名称**作为云端 key 的文件名部分。
- 占位文件记录池内真实路径（`pool-path`）+ 云端 key + md5。

```
右键 movie.mp4
  → 1. 上传到云端 (S3)，key 含占位文件名 movie.mp4
  → 2. 原文件 movie.mp4 → 搬入池：~/BigFiles/<hash>
  → 3. 原地生成占位文件 movie.mp4.bigfile
双击 movie.mp4.bigfile
  → 池中 ~/BigFiles/<hash> 存在 → 直接打开它
  → 不存在 → 从云端下载回池 → 打开
sync movie.mp4.bigfile
  → 计算池中 ~/BigFiles/<hash> 的 md5 → 有改动 → 以 movie.mp4 为名上传到云端
```

## Storage Adapter Interface

```go
type Storage interface {
    Upload(ctx, key string, r io.Reader, size int64, opts UploadOpts) (ETag, error)
    Download(ctx, key string, w io.Writer) error
    Exists(ctx, key string) (bool, error)
    Delete(ctx, key string) error
    Rename(ctx, fromKey, toKey string) error   // copy+delete，尽量服务端
    Stat(ctx, key string) (Size, ETag, error)
}
```

- v1 实现：`S3Adapter`（aws-sdk-go-v2）。
- 大文件上传用 **S3 multipart**；下载支持 range（恢复用）。
- 注册表：`map[string]func(cfg) (Storage, error)`，`config.storage.type` 选择。

## CLI Commands

| 命令 | 作用 |
|---|---|
| `bigfile init` | 初始化配置向导（endpoint/bucket/凭据/阈值/删除策略/池目录/watch） |
| `bigfile convert <file>` | 上传 + 原文件搬入池（`pool_dir/<hash>`）+ 原地生成占位文件（事务顺序，见「事务与补偿」） |
| `bigfile sync <placeholder>` | 把池中源文件改动同步到云端（以占位文件名为对象名），**成功后**更新占位 md5/etag/synced-at |
| `bigfile check <placeholder>` | 池中 md5 vs 占位记录 vs 远程 etag，输出状态（unchanged/dirty/lost/remote-changed/remote-missing） |
| `bigfile check --all` | 遍历 index 检查全部（Obsidian 启动时兜底调用） |
| `bigfile restore <placeholder>` | 从云端下载回当前机器池（双击占位时调用；池中已有则直接打开） |
| `bigfile link-rename <placeholder> <newname>` | 重命名联动：改映射 + 远程 rename |
| `bigfile unlink <placeholder>` | 删除占位：按 delete 策略询问/删除远程；**不影响池中文件** |
| `bigfile gc` | 清理孤儿（`--pool` 池内无引用文件 / `--remote` 云端无引用对象 / `--dry-run` 预览） |
| `bigfile watch` | 常驻监听池目录（FSEvents + 占用检测），见「关闭检测」；`watch.enabled` 控制 |
| `bigfile config` | 查看/修改配置 |

### 命令退出码
`0` 成功 / `1` 一般错误 / `2` 需要用户交互（右键时无 UI 则跳过询问、按配置默认执行）。

## Change Detection & Sync

- **本地改动**：计算池中源文件 md5（分块流式计算，大文件不整载入内存）。
- 占位文件记录 `md5`（上次同步值，**只在 sync 成功后更新**）。
- `check` 状态判定：
  - 池文件存在 && md5 相同 → `unchanged`
  - 池文件存在 && md5 不同 → `dirty`（有改动，提醒）
  - 池文件不存在 && 远程存在 → `lost`（可 restore）
  - 远程不存在 && 池文件存在 → `remote-missing`
  - 远程 etag 与占位记录不符 → `remote-changed`（云端被改）
  - `dirty` 且 `remote-changed` 同时成立 → **conflict（冲突）**
- **冲突策略（已确认：后写者覆盖）**：`sync` 前比较 `synced-at`（或最后修改时间），时间戳较新者为胜方：
  - 云端更新 → 本地覆盖上传到云端
  - 本地更新 → 上传覆盖云端
  - 双方同时改且时间戳无法判定 → 不自动覆盖，提示用户选择
- Obsidian 插件自动模式：
  - 「只检测」：发现 dirty → Notice 提醒用户
  - 「直接同步」：dirty → 自动调 `bigfile sync`
  - 手动：用户右键/命令触发

## 关闭检测（任意 App 编辑后同步）— watch 模块

- **目标**：用户在任意系统 App 中编辑池中源文件，关闭后按策略同步。
- **机制**（确定性，非安静期猜测）：
  1. **FSEvents** 常驻监控**池目录**（仅 `pool_dir` 一个目录，非全盘），发现内容变化 → 标记该池文件 `dirty` 且进入「占用探测」。
  2. **占用探测**：`lsof <pool-file>`（macOS 自带）周期性探测（1–2s），**一旦从「有进程占用」变为「零占用」= 文件被关闭的确定性信号** → 计算 md5 → 按策略（自动上传 / 只标记提醒）处理。
- **任意 App 覆盖**：无论 Final Cut / 预览 / 播放器，只要它打开着池文件，占用不释放；关闭瞬间被探测到。
- **开启方式**：`watch.enabled: true` 时 `bigfile watch` 常驻（用户明确要求才开，不是默认 7×24）。Obsidian 插件可托管启动/停止该进程。
- **说明**：`fsevents` 无「进程级打开/关闭」事件，`lsof` 占用检测是 macOS 上确定性的「关闭」判据；静置定时不作为判据。

## Obsidian Plugin Integration

- 识别：扫描 `vault.getFiles()`，文件名以 `.bigfile` 结尾且首行匹配 `BIGFILE v1`。
- 双击下载：`workspace.on('file-open')` 或注册自定义扩展，拦截 `.bigfile` → 调 `bigfile restore <path>` → Notice 结果。（Obsidian 无法直接覆盖双击已有文件类型的默认行为，需用 `editor-drop` / `file-open` 事件或 `registerExtensions` 把 `.bigfile` 注册为自定义视图。）
- 事件联动：
  - `vault.on('rename')` → 若涉及 `.bigfile` → 调 `bigfile link-rename`
  - `vault.on('delete')` → 若涉及 `.bigfile` → 调 `bigfile unlink`
  - `vault.on('create'|'modify')` → 阈值检查 → dirty 判定 → 自动模式动作
- 配置面板（plugin settings tab）：
  - 阈值（MB）、自动/手动、自动模式下「只检测/直接同步」、CLI 路径、删除询问开关

## Right-click Integration (macOS) — Finder 仅系统层

**原则（用户已确认）**：Finder 只做系统层面（右键菜单发起动作）；占位文件的查看/双击/进度/暂停/取消等交互**全部在 Obsidian 插件内实现**。不做最小 App、v1 不做 Finder Sync 扩展。

- **v1**：`bigfile init` 生成 `.workflow` bundle 放入 `~/Library/Services/`：
  - Info.plist：`NSServices` 声明接收「files or folders」in Finder
  - `document.wflow`：`COMMAND_STRING = "/path/to/bigfile convert \"$@\""`，shell `/bin/zsh`
  - 服务名：「BigFile — 转换为托管文件」「BigFile — 同步」
  - 生效：`/System/Library/CoreServices/pbs -flush`；卸载：删除 `.workflow` 即可
- **macOS 26+ 升级**：Tahoe Action（`.action` bundle）提供全 Finder 右键菜单，无需文件夹授权，无 Xcode 分发问题（后续版本，需 Xcode+Swift+签名）。
- **权限说明**：Tahoe Action / 右键菜单不需要全盘权限；CLI 只访问「用户明确转换的文件」（池目录与 vault）。若池目录或 vault 位于「桌面/文稿/下载」，macOS TCC 首次访问会弹授权，用户允许后永久生效；池目录放主目录（`~`）顶层则不触发 TCC。

## Interaction Model（Obsidian 内交互）

- **占位文件图标**：`.bigfile` 显示**源文件类型图标**（.mp4 → 视频图标）；未下载时叠加「下载标识」（角标/半透明）提示云端有、本地未下载。
- **双击占位**：
  - 池中源文件存在 → **用系统默认应用打开池文件**（Obsidian 无法打开 vault 外文件；插件调 Electron `shell.openPath(池路径)`，等价于 Finder 双击）
  - 不存在 → 触发下载（从云端下载回池 → 下载完成后用系统默认应用打开）
- **下载途中**：显示进度（CLI `--progress json` 输出 / 进度文件，插件轮询）；**双击暂停/继续**（进程信号）；**右键取消删除下载任务**。进度/暂停/取消只管理**下载阶段**，打开后由系统 App 接管。
- **状态提示**：dirty（有改动）→ 按策略提醒/自动同步；lost → 提示可下载；conflict → 提示冲突。

## Delete Semantics

- 配置项：`delete.remote`（true=同时删远程 / false=仅删本地映射）、`delete.ask`（true=询问 / false=直接执行）。
- Obsidian 内删除占位文件（vault `delete` 事件）→ 插件调用 `bigfile unlink` → CLI 按配置处理（交互式询问在终端；右键/插件场景无 UI 时按 `delete.ask` 配置决定）。
- **占位文件删除 ≠ 池中文件删除 ≠ 云端删除**，三者独立生命周期。池文件由 `bigfile gc --pool` 清理（无占位引用者）。
- Obsidian 的 `vault.delete` 是 Obsidian 自己删文件，插件用「事件后补偿」调用 CLI。

## 事务与补偿（convert/rename/restore 的安全属性）

跨「本地文件 + 云端对象 + 索引」无单一原子事务，采用**顺序提交 + 补偿**：

```
convert:
  ① 算上传前 md5
  ② 上传云端（multipart）→ 成功才继续
  ③ 上传后重算本地文件 md5 → 与 ① 一致才继续（防止上传途中文件被修改）
  ④ 写 index 记录（状态 pending）→ 原子写
  ⑤ 搬原文件进池（同盘 os.Rename 原子；跨盘先复制后删）
  ⑥ 原地写占位文件（含 pools 映射）
  ⑦ 更新 index（committed）
  失败任一步 → 回滚到上一个 committed 点；残留孤儿（云端对象/池文件/索引行）由 `bigfile gc` 清理
```

- `rename`：先远端 CopyObject → 成功后再改本地占位与 index；失败则远端新对象孤儿 → gc。
- `restore`：下载到池临时文件 → 校验大小/md5 → 落位 `pool_dir/<hash>` → 更新 index。
- **并发**：index 文件加**进程锁（flock）**，同一时刻仅一个 CLI 进程写 index/占位；`sync`/`convert`/`check --all` 互斥。

## 边界与兜底（Edge Cases）

- **占位文件损坏**：解析失败 → 标记「占位文件损坏」，拒绝操作并提示，不静默当普通文件。
- **convert 前文件被占用**：`lsof` 探测，占用中提示「文件正被使用，请先关闭」，不强行上传。
- **多文件右键**：右键菜单传多个文件 → CLI 循环处理（逐个 convert，各自事务）。
- **时间戳跨机器**：`synced-at` 等一律 UTC。
- **下载断点续传**：S3 Range 请求，临时文件记录已下载字节数，中断后续传。
- **云端对象被外部删除**：check → `remote-missing` → 提示「云端文件丢失」。
- **Obsidian 关闭时下载**：下载是独立 CLI 进程，Obsidian 关闭不影响下载继续。
- **阈值默认 100MB**，可配置；低于阈值不触发 convert。

## Config & Credentials

```yaml
storage:
  type: s3
  endpoint: https://xxx.r2.cloudflarestorage.com   # 兼容 OSS/COS/MinIO
  bucket: my-vault-bucket
  region: auto
  credentials:                                       # 二选一
    from: keychain   # 或: from: file
threshold_mb: 100
pool_dir: ~/BigFiles            # 本地大文件池，随机 hash 平铺
watch:
  enabled: false               # 关闭检测常驻监听（FSEvents+占用探测），默认关
  poll_interval_s: 2           # lsof 占用探测间隔
delete:
  remote: false
  ask: true
sync_mode_plugin: auto        # auto | manual
auto_sync_action: notify      # notify(只检测) | sync(直接同步)
```

- 凭据优先 **macOS keychain**（`security add-generic-password`），回退 `~/.config/bigfile/credentials.json`（0600）。
- Windows 后续：Credential Manager。

## Data Flow

1. **convert**：右键选中文件 → CLI 校验大小/阈值 → multipart 上传（key 以原文件名为基础）→ **原文件搬入池**（`~/BigFiles/<hash>`）→ 原地写占位文件 → 更新 index。
2. **rename 联动**：Obsidian rename 事件（或手动 check）→ `link-rename` → S3 服务端 CopyObject 到新 key + 删除旧 key → 更新占位文件 `original-name`/`key`/`synced-at`。
3. **restore/打开**：双击占位 → CLI 检查池中源文件 → 存在则直接打开；不存在 → 从 S3 GET 下载回池（`~/BigFiles/<hash>`）→ 打开。
4. **sync**：CLI 计算池中源文件 md5 → 与占位记录比对 → 有改动则分片重传（以占位文件名为上传名）→ 更新占位文件 md5/etag/synced-at。

## Safety 修正（池模式）

- `convert` 原子性：**先上传成功 → 再搬原文件进池 → 最后写占位文件**。任一步失败：上传失败则原文件不动；搬移失败则回滚上传对象或提示。
- `restore` 下载到池临时文件，校验大小/md5 一致后才落位 `~/BigFiles/<hash>`。
- 池中文件被用户手动删除 → 占位文件 check 状态 = `lost`，双击触发云端恢复。

## Rollback & Safety

- `convert` 原子顺序：**上传成功 → 搬原文件进池 → 写占位文件**。任一步失败 → 原文件不动、报错（上传成功但搬移失败时，记录待清理对象供重试）。
- `restore` 下载到池临时文件，校验大小/md5 一致后才落位 `~/BigFiles/<hash>`。
- 删除联动：占位文件删除 ≠ 池中源文件删除；池中文件由用户自行管理（可手动清理，恢复时云端兜底）。
- index.json 每次操作原子写（写临时文件 + rename）。

## Compatibility / Migration

- 占位文件格式带版本号，`BIGFILE v1`；解析器未知版本时报错提示升级。
- CLI 从 v1 到 v2 配置迁移：`config` 命令提供 `migrate`。

## Trade-offs

- **右键 + 手动同步**：牺牲了全自动 7×24，换来简单可靠、可控性高（用户明确不要常驻监听）。
- **CLI 无守护进程**：Obsidian 关闭时无法自动同步 → 由 Obsidian 启动时补一次 `check --all` 兜底。
- **重命名联动依赖事件**：Obsidian 外重命名（Finder 直接改）→ 依赖手动 `check` 发现（占位记录 original-name 与文件名不符 → 提示）。
- **S3 multipart 复杂度**：换取大文件可靠上传/断点。

## Open Design Items

均已确认：
1. convert 后原文件 → **搬入本地大文件池**（`~/BigFiles/<hash>`，随机 hash 平铺，可配置）。
2. 占位文件 → **原地** `movie.mp4.bigfile`。
3. Obsidian 双击拦截 → **自定义扩展/视图**（`registerExtensions('.bigfile')`）。

（注：以上旧版「回收站」设计已被本地大文件池取代，见 Safety 修正 与 Trade-offs 中 pool 相关条目）
