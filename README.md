# MediaConveyor

**MediaConveyor** 是一个基于 Python 的轻量级自动化工具，用于监听指定目录中的音视频文件，并在文件写入完成后自动调用 FFmpeg 进行处理。它非常适合需要自动化音视频转码、压缩或格式转换的场景。

📝 [更新日志](./CHANGELOG.md)

> 本项目基于 [SmartArchiver](https://github.com/HexStan/SmartArchiver) 的常驻任务骨架重构而来，继承了其调度、实例控制与工程化设施；领域功能自 MediaConveyorV1 移植。配置格式与 V1 不兼容，迁移说明见 [CHANGELOG](./CHANGELOG.md)。

## 启发与背景

该项目受到 [jlesage/docker-handbrake](https://github.com/jlesage/docker-handbrake) 项目中的 `autovideoconverter` 功能的启发，借鉴了其核心逻辑。由于 HandBrake 对于 Linux 上 VAAPI 和 AMD GPU 私有驱动的支持不佳，所以我开发了此项目。

## 特性

- **目录监听**：支持持续监听（固定间隔 / cron）或作为一次性脚本运行。
- **多任务支持**：在单个配置文件中定义多个独立的监听和处理任务，支持任务依赖（`depends_on`）。
- **文件稳定性检测**：通过检测文件修改时间和大小变化，确保只处理已完全写入的文件，避免处理正在下载或复制中的不完整文件。
- **文件过滤**：按文件名（fnmatch 流水线）与媒体属性（时长/码率/帧率/分辨率/编码，经 ffprobe）筛选文件。
- **自定义 FFmpeg 命令**：支持完全自定义的 FFmpeg 处理命令与备用命令（自动切换），灵活应对各种音视频处理需求。
- **状态管理**：SQLite 状态库记录处理状态与失败计数，防止重复处理；源文件内容变化后自动重新处理。记录仅在义务存续期间保留：源文件被删除、备份或直传移出源目录后不留条目。
- **源文件善后**：处理完成后按配置立即删除、延迟删除、备份归档或保留在原地。
- **实例控制**：`start` / `log` / `stop` / `run-once` 子命令管理后台实例；单实例锁在 Windows / macOS / Linux 上均有效。
- **平滑停止**：`stop --fast` 立即中止（FFmpeg 子进程整树终止，不留孤儿）/ 默认完成当前文件 / `--slow` 完成本轮。
- **配置热重载**：修改 `config.toml` 后自动生效，加载失败回退备份配置。
- **Docker 支持**：镜像内置 FFmpeg 与 VAAPI/NVIDIA 驱动，支持 GPU 加速。

## 安装与运行

### 方式一：Docker 运行（Linux 环境推荐）

1. 准备配置文件：

   ```bash
   cp config/config.example.toml config/config.toml
   ```

   按需编辑 `config/config.toml`，各项含义与取值范围见下方「配置项详解」。

2. 使用 Docker Compose 启动：

   ```bash
   docker-compose up -d
   ```

额外说明：

- 镜像基于 `python:3.15-slim-trixie`，内置 FFmpeg 二进制版与 VAAPI/NVIDIA 驱动。
- 容器内工作目录为 `/app`，所有相对路径配置均以该目录为基准。

### 方式二：便携版运行（Windows 和 macOS 环境推荐）

1. 在 [Release 页面](https://github.com/HexStan/MediaConveyorV2/releases) 中根据平台下载最新版本的程序包。

   > 由于 GitHub macOS Runner 资源紧张，现暂停提供 macOS 平台便携版，期间 macOS 用户可参照下文「基于源码构建便携版的方式」自行构建。
   >
   > 注意：由于已经没有 macOS 环境可用于测试，不保证在该平台上的可用性。

2. 将程序包解压缩至系统中。
3. 参考程序包内置的 `config.example.toml` 编写 `config.toml`。
4. 选择运行方式（以 Windows 为例）：
   1. 前台运行：直接双击解压后的 `MediaConveyor.exe`。

   2. 后台常驻运行：

      ```powershell
      ./MediaConveyor.exe start
      ```

      执行后，检查控制台中输出的日志信息。如果正常运行，可以关闭控制台窗口，程序会保持运行。

   3. （可选）设置开机启动：

      1. 在键盘上按下 Win + R 组合键调出运行窗口，输入 `taskschd.msc`，回车。
      2. 单击右侧的 `创建任务…`。
      3. 在弹出的“创建任务”窗口中，按如下方式配置：
         - `常规` 选项卡：
           1. `名称` 填写 `MediaConveyor`。
           2. 勾选 `使用最高权限运行`，防止文件因权限问题而无法操作。
           3. `配置` 选择 `Windows 10`。
         - `触发器` 选项卡：
           1. 点击左下角的 `新建…`。
           2. `开始任务` 选择 `登录时`。
           3. 点击 `确定`。
         - `操作` 选项卡：
           1. 点击左下角的 `新建…`。
           2. 点击 `浏览…`，进入应用程序放置的目录，选择 `MediaConveyor.exe`。
           3. `添加参数(可选)` 填写 `start --quiet`。
           4. 点击 `确定`。
         - `条件` 选项卡：如果没有特殊需求，则取消勾选该选项卡内的所有选项。如果有选项处于置灰状态，则先勾选所有置灰选项的上一级选项，使其变为可选择状态，再自底向上地取消勾选所有选项。
         - `设置` 选项卡：取消勾选 `如果任务运行时间超过以下时间，停止任务`。
      4. 所有选项卡配置完毕后，点击 `确定`。

基于源码构建便携版的方式：

```bash
uv run --group build python scripts/build_executable.py    # 构建当前平台的 onedir 发行包
```

- 产物为 `dist/MediaConveyor-<版本>-<平台>.zip`。
- 构建脚本会联网下载对应平台的 FFmpeg（版本见 `[tool.mediaconveyor].ffmpeg_version`），包内 `licenses/` 附带其 GPL 许可文本与源码获取说明。

### 方式三：源码运行

1. 准备运行环境：
   1. 安装 Git
   2. 安装 **[uv](https://docs.astral.sh/uv/)**
   3. 安装 FFmpeg 并配置环境变量
2. 选择一个目录，克隆仓库：
   ```bash
   git clone https://github.com/HexStan/MediaConveyor.git
   cd MediaConveyor
   ```
3. 安装依赖：
   ```bash
   uv sync --all-groups
   ```
4. 参考 `config/config.example.toml` 编写 `config.toml`。
5. 选择运行方式：
   - 前台运行：
     ```bash
     uv run python main.py
     ```
   - 后台常驻运行：
     ```bash
     uv run python main.py start
     ```

### 子命令说明

三种运行方式共用同一套子命令，仅调用形式不同：源码运行为 `uv run python main.py <子命令>`，便携版为 `./MediaConveyor.exe <子命令>`，Docker 为 `docker exec <容器名> python main.py <子命令>`（`docker stop` 停止容器等同于 `stop --fast`）。以下统一以源码运行形式示例。

| 子命令 | 说明 |
| --- | --- |
| `start` | 后台启动实例：以分离式子进程拉起实例并脱离终端，随后在本终端滚动显示运行日志，窗口可随时关闭（实例保持后台运行）；`--quiet` 不跟随日志，确认实例已启动（持有实例锁）后即返回，超时未确认则报错退出。已有同名实例运行时拒绝重复启动 |
| `log` | 滚动显示运行中实例的日志，自动跟随跨天轮转产生的新日志文件；`-n` / `--lines N` 指定初始显示的最近 N 行日志（默认 100）。Ctrl+C 结束跟随，不影响实例运行 |
| `stop` | 停止运行中的实例，三级停止语义：默认完成当前文件后停止；`--slow` 等本轮任务全部结束后停止；`--fast` 立即中止处理（FFmpeg 子进程整树终止，不留孤儿），5 秒内未退出则强制结束 |
| `run-once` | 让处于调度休眠期的常驻实例立即执行一轮任务，随后滚动显示日志；`--quiet` 收到受理确认后即返回。指令仅在实例休眠等待下轮调度时受理——实例正在执行任务时到达的指令会被忽略，此时按失败退出 |

## 更新便携版

1. 在 [Release 页面](https://github.com/HexStan/MediaConveyorV2/releases) 中下载最新版本的程序包。
2. 停止所有正在运行的 MediaConveyor 实例。
3. 进入便携版的放置目录，删除 `_internal` 目录和 `MediaConveyor` 文件（Windows 平台上为 `MediaConveyor.exe`）。
4. 将刚刚下载的新版程序包解压至放置目录。如果有文件冲突，则选择覆盖。

## 卸载便携版

1. 停止所有正在运行的 MediaConveyor 实例。
2. 删除整个便携版的放置目录。如果你需要保留配置，请提前备份目录内的 `config` 目录。
3. 如果你以前文建议的方式配置了开机启动，则进入 `taskschd.msc` 删除对应条目。

本应用程序不会在运行目录以外的位置写入用户数据或日志，仅会在系统缓存目录写入少量用于跨实例通信的标识文件，因此至此已经完全卸载。

## 配置项详解

本节逐条讲解 `config/config.toml` 的全部配置项；完整可复制的配置骨架见 `config/config.example.toml`。各小节开头的速查表供快速查阅，随后的条目按取值范围与行为语义展开。

### 阅读说明

- **配置文件**：TOML 格式，位于 `config/config.toml`。程序启动时加载；常驻运行期间修改后自动热重载，加载失败时回退最近一次成功加载的备份 `config/config.backup.toml`（随每次成功加载自动生成）。
- **失败语义分三类**，各条目的违规后果均标注属于哪类：
  - **致命**：全局配置或文件结构非法——启动期报错退出，热重载期回退备份配置；
  - **跳过任务**：单个 `[[tasks]]` 条目非法——记错误日志并跳过该任务，其余任务照常运行；
  - **警告降级**：个别字段非法或组合冲突——告警后按降级语义继续运行。
- **未知字段**：`[[tasks]]` 与 `[tasks.filter]` 内出现未声明的键（含拼写错误）将拒绝该任务——配置文件驱动的工具里字段拼错会静默失效，故显式报错；顶层与 `[schedule]` 内的未知键则被忽略。
- **相对路径基准**：`log_dir` / `data_dir` 以应用根目录为基准（源码运行为仓库根目录，打包运行为可执行文件所在目录），与启动时的工作目录无关；任务路径（`source_dir` 等）按启动时的工作目录解析（Docker 镜像的工作目录为 `/app`）。

### 全局配置（顶层键）

| 配置项 | 必填性 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `instance_name` | 选填 | `"mediaconveyor"` | 实例标识名 |
| `log_dir` | 选填 | `"./logs"` | 日志目录 |
| `data_dir` | 选填 | `"./data"` | 状态数据库目录 |
| `max_log_files` | 选填 | `0` | 日志保留天数，`0` 表示不清理 |
| `log_level` | 选填 | `"INFO"` | 日志级别 |

- **`instance_name`**：实例运行时文件的公共基名——锁文件、PID 文件、控制文件、运行状态文件位于系统临时目录（目录由程序按平台决定，不可自定义），日志文件名以它为前缀。运行同一程序的多份副本时需保证互不相同；实例控制子命令（`start` / `log` / `stop` / `run-once`）依据同一配置定位运行中的实例。仅接受纯名称：不允许路径分隔符，也不允许 `.` / `..`。未配置或非法时回退默认标识 `mediaconveyor` 并记录警告（警告降级）。
- **`log_dir`**：日志文件按天滚动。非法类型 → 致命。
- **`data_dir`**：SQLite 状态库所在目录（数据库文件固定为 `state.db`），记录处理状态与失败计数，是防重复处理、失败计数与备用命令切换判定的唯一依据。非法类型 → 致命。
- **`max_log_files`**：启动时与日期变化时清理旧日志文件，只保留最近 N 天。范围：≥ 0 的整数，`0` 表示不清理；负数或非法类型 → 致命。
- **`log_level`**：`DEBUG` / `INFO` / `SUCCESS` / `WARNING` / `ERROR` / `CRITICAL`，大小写不敏感；`SUCCESS` 为本程序注册的自定义级别。排查问题时设为 `"DEBUG"`，日志会输出每个文件被跳过的具体原因。非法值 → 致命。

### 调度配置 `[schedule]`

省略整个 `[schedule]` 节即**一次性运行**：扫描处理一轮后自动退出，适合手动触发或配合系统级定时器（如 cron）使用。配置了本节则**常驻运行**，按 `mode` 指定的节奏循环扫描，可用 `stop` 子命令停止；处于调度休眠期时可用 `run-once` 立即触发一轮。

| 配置项 | 必填性 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `mode` | 常驻运行时必填 | 无 | `"interval"`（固定间隔）/ `"cron"`（cron 表达式） |
| `interval_seconds` | `mode = "interval"` 时必填 | 无 | 扫描间隔（秒），大于 0 的数字 |
| `cron_expr` | `mode = "cron"` 时必填 | 无 | cron 表达式（5 段：分 时 日 月 周） |
| `first_run_delay` | 选填 | `-1` | 首轮扫描的延迟（秒） |

- **`mode`**：取其他值 → 致命。
- **`interval_seconds`**：`interval` 模式下未配置或 ≤ 0 → 致命。
- **`cron_expr`**：`cron` 模式下未配置 → 致命。
- **`first_run_delay`**：`-1`（默认）等待至下个调度时间点再执行首轮；`0` 启动后立即执行；正数等待 N 秒后执行首轮。

### 任务配置 `[[tasks]]`

每个 `[[tasks]]` 节定义一个独立的监听与处理任务，多个任务按配置顺序逐个执行（依赖门禁见「多任务与依赖」）。必填四项：`source_dir`、`dest_dir`、`ffmpeg_cmd`、`output_filename`，其余选填。

| 配置项 | 必填性 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `source_dir` | 必填 | — | 源目录（递归扫描） |
| `dest_dir` | 必填 | — | 目标目录（保持源目录的子目录结构） |
| `ffmpeg_cmd` | 必填 | — | FFmpeg 参数模板（主命令） |
| `output_filename` | 必填 | — | 输出文件名模板（主/备命令共用） |
| `id` | 选填 | 无 | 任务标识，供其他任务 `depends_on` 引用 |
| `name` | 选填 | 无 | 任务名称，仅用于日志展示 |
| `depends_on` | 选填 | 空 | 依赖的前置任务 id 列表 |
| `process_order` | 选填 | `"default"` | 待处理文件的处理顺序 |
| `ffmpeg_cmd_fallback` | 选填 | 空 | FFmpeg 参数模板（备用命令） |
| `fallback_count` | 选填 | `0` | 主命令连续失败多少次后切换备用命令 |
| `failure_count` | 选填 | `3` | 单个文件失败次数上限 |
| `failure_dir` | 选填 | 空 | 失败隔离目录 |
| `ffmpeg_timeout` | 选填 | `0` | 单文件 FFmpeg 处理超时（秒） |
| `stable_duration` | 选填 | `0` | 文件稳定性检查等待（秒） |
| `remove_source` | 选填 | `false` | 处理成功后是否删除源文件 |
| `source_expired_minutes` | 选填 | `0` | 延迟删除等待（分钟） |
| `backup_dir` | 选填 | 空 | 源文件备份目录 |

- **`source_dir` / `dest_dir`**：源目录递归扫描（含所有层级子目录），输出保持源文件的子目录结构写入目标目录。二者不得相同或存在嵌套关系（任一位于另一之内）——输出写入扫描树会形成"输出再被扫描"的反馈回路。违反 → 跳过任务。
- **`id`**：合法字符为 `a-z`、`A-Z`、`0-9`、`-`、`_`，须在所有任务中唯一。非法值（非字符串或字符不符）**降级为无 id**：任务照常执行，但不可被 `depends_on` 引用（警告降级）；与其他任务重复时，先出现者获得该 id，后出现者整任务被跳过。
- **`name`**：仅用于日志展示，不参与任何逻辑。
- **`depends_on`**：字符串或字符串数组（单个字符串视为单元素列表），引用前置任务的 `id`：所有前置任务在本轮完成后才会执行本任务。仅允许引用配置顺序中位于本任务之前的任务 id——配置顺序即执行顺序，依赖只是门禁。引用不存在的 id、引用自身或位于后方的任务 → 跳过任务；前置任务因配置错误被跳过时，本轮依赖它的任务同样无法执行。
- **`process_order`**：待处理文件清单确定后按此顺序逐个处理（直传文件与 FFmpeg 处理文件在同一队列中一起排序）。取值（大小写不敏感）：
  - `"default"`（默认）：保持扫描顺序（目录名排序后深度优先遍历）；
  - `"alphabetic"`：按相对路径字典序（大小写不敏感）；
  - `"largest_first"` / `"smallest_first"`：按文件大小从大到小（如尽早释放磁盘空间）/ 从小到大（如尽快出结果）；
  - `"newest_first"` / `"oldest_first"`：按修改时间从新到旧 / 从旧到新。

  大小、时间或路径相同的平局保持扫描顺序。非法值 → 跳过任务。
- **`ffmpeg_cmd`**：FFmpeg 参数模板（主命令），写法详见「FFmpeg 命令模板」。
- **`output_filename`**：输出文件名模板，主/备命令共用。可用占位符 `{basename}`（源文件名不含扩展名），输出扩展名直接写在模板里。渲染结果必须是纯文件名——不允许路径分隔符与 `.` / `..`，保证输出永远落在 `dest_dir` 的子树内。模板错误在加载期即拒绝任务。

- **`ffmpeg_cmd_fallback`**：备用 FFmpeg 参数模板：主命令连续失败 `fallback_count` 次后，该文件改用备用命令处理。与主命令共用 `output_filename`，无需单独配置输出文件名。
- **`fallback_count`**：主命令连续失败达到该次数后切换备用命令；主命令一旦成功即清零，后续文件仍从主命令开始。切换后该文件持续使用备用命令，备用命令的失败计入普通失败计数（受 `failure_count` 约束）。范围：≥ 0 的整数。配置了本项（大于 0）但未配置 `ffmpeg_cmd_fallback` → 跳过任务；反之配置了 `ffmpeg_cmd_fallback` 而本项保持默认 `0` 时，备用命令永远不会被启用。
- **`failure_count`**：单个文件处理失败次数上限，达到后永久跳过该文件（成功一次即清零）。范围：≥ 0 的整数；`0` 表示永不因失败而跳过，失败文件每轮重试。
- **`failure_dir`**：失败隔离目录：文件失败次数达到 `failure_count` 上限后移入该目录（保持子目录结构），移动成功后失败记录随之清除——之后放回源目录的同名文件将从头处理。未配置时，达到上限的文件永久留在源目录、不再处理。`failure_count = 0`（永不因失败跳过）时本项不生效（警告降级）。位置约束见「任务路径位置约束」。
- **`ffmpeg_timeout`**：单个文件的 FFmpeg 处理超时（秒），超时终止 FFmpeg 进程并按一次失败计数。范围：≥ 0，`0` 表示不限。
- **`stable_duration`**：文件稳定性检查：处理前等待 N 秒后复查文件大小，仍在变化则判定文件正在写入（下载、拷贝中），本轮跳过、下轮重试。范围：≥ 0，`0`（默认）表示不检查。

**源文件善后**：`remove_source` / `source_expired_minutes` / `backup_dir` 三个字段共同决定处理成功后源文件的去向：

| 配置组合 | 源文件去向 |
| --- | --- |
| `remove_source = false`（默认）且不配置 `backup_dir` | 保留在原地（成功记录兼防重复：源文件内容变化后自动重新处理） |
| `remove_source = false` 且配置 `backup_dir` | 处理成功后移入备份目录（保持子目录结构） |
| `remove_source = true` 且 `source_expired_minutes = 0`（默认） | 处理成功后立即删除 |
| `remove_source = true` 且 `source_expired_minutes > 0` | 延迟删除：成功 N 分钟后删除（窗口期靠成功记录防止重复处理） |

> `remove_source = true` 时 `backup_dir` 被忽略（警告降级）；`backup_dir` 为空字符串视为未配置。`source_expired_minutes` 范围：≥ 0。

### 任务路径位置约束

- `dest_dir` 与 `source_dir` 不得相同或互相嵌套；
- `backup_dir`、`failure_dir` 不得等于或位于 `source_dir` / `dest_dir` 之内——善后移动会与源树/输出树互相破坏，`failure_dir` 位于源树内还会陷入"失败 → 移走 → 重扫 → 再失败"的死循环；
- `failure_dir` 不得与 `backup_dir` 相同——成功归档与失败隔离混放会互相覆盖同名文件。

违反上述任一约束的任务在加载期被拒绝（记错误日志，其余任务照常运行）。

### 过滤配置 `[tasks.filter]`

`[[tasks]]` 节后紧邻的 `[tasks.filter]` 节是该任务的过滤条件。不配置任何条件时，处理源目录中的所有文件。

**文件名匹配（fnmatch 流水线）**

三个 pattern 列表均为选填的 fnmatch 模式数组，匹配**相对 `source_dir` 的文件路径**（路径分隔符统一为 `/`，匹配不区分大小写），按以下顺序流水线过滤、命中即停：

| 顺序 | 判定 | 命中 | 未命中 |
| --- | --- | --- | --- |
| 0 | 文件名以 `.mc-ffmpeg-part.` 开头或以 `.mc-part` 结尾（本工具瞬态文件保留名） | 无条件跳过，不受任何 pattern 影响 | 进入下一步 |
| 1 | `include_patterns` | 进入下一步 | 跳过（不填或为空则默认包含所有文件） |
| 2 | `exclude_patterns` | 跳过 | 进入下一步 |
| 3 | `passthrough_patterns` | 直传：不经 FFmpeg 直接移动到目标目录 | 进入属性过滤与 FFmpeg 处理 |

保留名规则最先执行且用户 patterns（含 `include_patterns` 全匹配）无法覆盖：链式任务（监听上游任务的 `dest_dir`）不会把写入中的中间产物当作待处理文件。

```toml
include_patterns = [ "alpha/*", "bravo*/*", "*charlie*.mp4" ]
# "alpha/*" 匹配名称为 alpha 的目录下的所有文件（包括所有层级子目录）
# "bravo*/*" 匹配名称以 bravo 开头的目录下的所有文件
# "*charlie*.mp4" 匹配路径包含 charlie 且以 .mp4 结尾的所有文件

exclude_patterns = ["*.tmp"]                 # 匹配到的文件将被跳过

passthrough_patterns = ["*.srt", "*.jpg"]    # 匹配到的文件（如字幕、封面图）不经过 FFmpeg，直接移动
```

> `passthrough_patterns` 命中的文件不触发 ffprobe、不受属性条件约束，但仍受 `file_mtime` 约束。

**媒体属性匹配**

范围型条件统一为 `{ min = ..., max = ... }`，省略的边界与显式写 `0` 均表示该边界不限。求值顺序：先 `file_mtime`，随后按下表顺序逐维度求值，任一不满足即跳过该文件。

| 筛选维度 | 说明 | 示例 |
| --- | --- | --- |
| `file_mtime` | 修改时间冷却（单一秒数，非范围）：文件需早于该阈值才进入处理，恰等于阈值视为已冷却。`0` 表示不筛选。 | `file_mtime = 300`（5 分钟前） |
| `size` | 文件大小范围。支持 `"100MB"`、`"1.5GiB"` 等人类可读格式，裸数字按字节。 | `size = { min = "100MB", max = "20GB" }` |
| `duration` | 媒体时长范围。支持 `"10s"`、`"2h"`、`"1h30m"`、`"1.5h"` 等写法，裸数字按秒。 | `duration = { min = "10s", max = "2h" }` |
| `total_bitrate` | 媒体总码率范围。 | `total_bitrate = { min = "1M", max = "50M" }` |
| `video_bitrate` | 视频流码率范围。 | `video_bitrate = { min = "500K" }` |
| `audio_bitrate` | 音频流码率范围。 | `audio_bitrate = { min = "64K", max = "320K" }` |
| `framerate` | 视频帧率范围（fps）。 | `framerate = { min = 24, max = 60 }` |
| `short_side` | 视频短边像素数范围，如 `720` 表示不小于 720p。 | `short_side = { min = 720, max = 2160 }` |
| `exclude_video_codecs` | 排除包含指定视频编码的文件（大小写不敏感）。 | `exclude_video_codecs = ["hevc", "av1"]` |
| `exclude_audio_codecs` | 排除包含指定音频编码的文件（大小写不敏感）。 | `exclude_audio_codecs = ["opus"]` |

> **单位语义**：容量遵循 IEC 80000-13——`KB/MB/GB/TB` 为十进制（1KB = 1000B），`KiB/MiB/GiB/TiB` 为二进制（1KiB = 1024B）；码率使用十进制词头（1Kbps = 1000bps），支持 `"500K"`、`"1Mbps"`、`"1000bps"` 等写法（bps/ps/b 后缀可省略）；裸数字一律按基础单位解释（容量为字节、时长为秒、码率为 bps）。写法非法（未知单位、无法解析的字符串）在加载期显式报错并拒绝任务——不会静默当作 0。
>
> **性能提示**：仅使用文件名匹配、`file_mtime` 和 `size` 时，程序不会调用 ffprobe，扫描速度更快。上表其余条件任一配置了非零边界（或编码排除列表非空）时，才会对候选文件执行 ffprobe。

### FFmpeg 命令模板

完整命令由三部分拼成：`ffmpeg` 可执行文件 → 程序预置参数 → 你的参数模板。可执行文件与预置参数由程序自动添加，模板中**只填写 FFmpeg 参数**。程序预置参数：

- `-y`：输出文件已存在时直接覆盖，防止极端情形下 ffmpeg 交互式询问挂起进程；
- `-nostdin`：禁用 stdin，避免前台运行时误按键停止正在进行的转码；
- `-nostats`：关闭 stderr 的周期性 stats 行；
- `-progress pipe:1`：进度协议输出到 stdout，供程序解析进度。

**占位符规则：**

- `{input}` → 源文件完整路径；`{output}` → 输出文件完整路径（目标目录下保持子目录结构，文件名由 `output_filename` 渲染决定）。
- 两个占位符的值由程序按运行平台自动加引号（Windows 双引号包裹，POSIX 经 shlex.quote），模板中**无需手写引号**——手写会与之叠加导致路径错误。
- `output_filename` 仅支持 `{basename}` 占位符（源文件名不含扩展名）。
- 多行书写合法（TOML 多行字符串），执行时自动合并为单行。
- 占位符之外的花括号在加载期显式报错并拒绝任务；如需书写字面花括号，用 `{{` / `}}` 转义。

**瞬态 part 文件**：处理期间 `{output}` 实际指向 `.mc-ffmpeg-part.<最终文件名>`，处理成功后原子改名为最终文件名——观察目标目录的消费者只会看到完整的最终文件。该前缀名属工具保留名，过滤器无条件跳过（见「过滤配置」）。

```toml
[[tasks]]
source_dir = "./source"
dest_dir = "./dest"
ffmpeg_cmd = """
-i {input} \
  -c:v libx264 \
  -preset fast \
  -crf 23 \
  {output}
"""
output_filename = "{basename}-encoded.mp4"
```

### 多任务与依赖

在配置文件中写多个 `[[tasks]]` 节即可定义多个任务：任务按配置顺序逐个执行，`depends_on` 在此之上加一道门禁——所有前置任务在本轮完成后才执行本任务。

```toml
# 第一组任务
[[tasks]]
id = "video"
name = "视频转码"
source_dir = "./videos"
dest_dir = "./output"
ffmpeg_cmd = '...'
output_filename = "{basename}.mp4"
[tasks.filter]
include_patterns = ["*.mp4", "*.mkv"]

# 第二组任务：等 "video" 任务本轮完成后才执行
[[tasks]]
name = "音频处理"
source_dir = "./music"
dest_dir = "./audio"
ffmpeg_cmd = '...'
output_filename = "{basename}.m4a"
depends_on = ["video"]
[tasks.filter]
include_patterns = ["*.flac", "*.wav"]
```

规则：

- 每个 `[[tasks]]` 节需紧邻自己的 `[tasks.filter]` 节（如果存在）。
- 任务间 `source_dir` 不得相同或嵌套——重叠目录的状态会互相干扰，加载期直接拒绝。
- 前置任务被跳过（配置错误或自身依赖未满足）时，本轮依赖它的任务同样无法执行；依赖门禁按轮次重置，不会跨轮累积。
- `id` 的字符集与唯一性规则、`depends_on` 的引用规则见「任务配置 `[[tasks]]`」对应条目。
