# AGENTS.md — ws 工作区结构与约定

> 受众：在本工作区工作的 AI 编码代理。人类阅读入口是根 [README.md](README.md)（纯索引）。
> 本文件是工作区约定的**单一来源**；本文件**不复制**项目索引与状态（那两份信息只维护在根
> README 与各 START_HERE，多份必漂移）。
> 沿革：§1–§6、§8 主体承接自原工作区 AGENTS.md 快照（`refer/`）；§7 为本机沉淀的
> 「新增 submodule 检查清单」。原工作区 `docs/ws-restructure-plan.md`（目录重组方案与
> 执行记录）尚未迁移。

## 1. 工作区规划

- 环境：Ubuntu 22.04 + NVIDIA RTX 5090（sm_120），CUDA 12.8/13.0，Python 3.10/3.12；torch 安装用根 `scripts/` 统一脚本。
- 结构：**编号项目目录 + 公共底座** 两层；每个顶层目录是一个独立项目（多为父仓库的子模块或含子模块）。

| 编号段 | 用途 |
|---|---|
| 1xx | 具身智能模型（VLA / 世界模型 / RL 框架） |
| 2xx | 非具身模型与工具 |
| 3xx | 真机部署、人形机器人、趣味复现 |
| 4xx | 预留，留空 |
| 5xx | 具身数据 infra（采集 / 重定向 / 遥操作 / 数据合成） |
| 无编号 | 公共底座：`models/`（权重软链）、`datasets/`（数据索引）、`assets/`（仿真资产）、`scripts/`（统一部署脚本）、`docs/`（工作区文档） |

- 目录命名 `NNN-kebab-case`，专有名词保留原大小写（`100-openVLA`、`502-DexAgent`）。
- 各项目用途 / 环境 / 验证状态：查根 README 索引表；怎么跑：查项目 START_HERE.md。
- **本机现状**：已迁移 1xx（100–105）、2xx（200–201）、300–302；5xx 全部、公共底座
  models/datasets/assets/docs 尚未迁移（见根 README「待迁移」段）。

## 2. 子项目标准结构

新建项目**必须**包含以下骨架（`[ ]` 为可选）：

```
NNN-project/
├── START_HERE.md    # 必需：入口。先讲怎么跑，再讲输入输出与控制方式；状态行用 ✅🟡⚠️
├── README.md        # 必需：详细说明（模型 IO、部署链路、技术细节）
├── .gitignore       # 必需：项目特有忽略（视频/权重/运行产物不入库）
├── docs/            # 必需：专题文档，命名 NN-主题.md
├── repos/           # 新建项目必需：上游仓库以子模块形式放这里
├── [scripts/]       # 项目脚本，命名 NN_动词_对象.sh/.py
├── [tests/]         # pytest 单元测试（仅测项目封装层；上游 submodule 自带测试不复制，见 §2.1）
├── [pics/]          # 实测截图 / 录屏
└── [config/]        # 本地配置；含密钥时必须 gitignore
```

**骨架盘点**（新项目按标准执行，老项目缺口按待补处理、不强制迁移）：

| 现状 | 项目 |
|---|---|
| 全达标 | 100、101、104 |
| 缺 `README.md`（START_HERE 已有，补齐时从 START_HERE 拆分详细内容） | 102、103、105、301、302 |
| 缺 `README.md` + `docs/` | 200-video |
| `repos/` 的历史兼容 | 上游代码位置不一：100/101 用 `repos/`、102 用 `3rd/`、103 用 `lingbot-*` 系列目录、105/300/301/302 直接放根。**不迁移**；agent 找上游代码时按此定位，别假设一定在 `repos/` |
| 整目录型子模块特例（待迁移） | `501-human-dexterous-teleop`：子模块 path 即项目目录本身，写在其内部的约定文件（README/START_HERE）**不进父仓库提交**，仅本地存在 |

### 2.1 tests/ 与运行约定

**tests/（pytest 单元测试）**：
- 只测**项目自己的封装层**代码（坐标系转换、action adapter、配置解析、路径推导等），不加载模型权重、不跑仿真。
- 上游 submodule 自带的 `tests/`（如 `repos/*/tests/`、`3rd/*/tests/`）**不复制、不并入**项目 `tests/`，需要时在 submodule 内独立运行。
- `scripts/` 下的验证脚本（加载权重、跑 MuJoCo rollout、benchmark）属于**集成验证**，保留在 `scripts/`，不搬进 `tests/`。
- 项目根需有 `pyproject.toml` 或 `pytest.ini`，至少配置 `testpaths = tests`；用 `pythonpath = .` 或 `src` 布局解决 import。
- 项目 `.gitignore` 加 `.pytest_cache/`、`.coverage`、`htmlcov/`。
- 运行：`pytest tests/`（已激活 venv）或 `uv run pytest tests/`（见下）。

**uv run（推荐运行方式）**：
- 项目优先用 `uv run` 执行命令，无需 `source .venv/bin/activate`；`uv run` 自动使用 `UV_PROJECT_ENVIRONMENT` 指向的项目 `.venv`。
- 项目根有 `pyproject.toml` 时，可在 `[tool.uv.scripts]` 定义快捷命令（如 `verify = "python scripts/01_openvla_verify.py"`），直接 `uv run verify`。
- 保留约定：`UV_PROJECT_ENVIRONMENT` 指向项目根 `.venv`、`UV_HTTP_TIMEOUT=600`；不要把 `UV_INDEX_URL` 写进 `.bashrc`。
- 在 submodule 内部运行 submodule 自己的命令时（如 `repos/openvla` 内 `make`），不在项目根用 `uv run` 间接调用，直接进 submodule 目录执行。

## 3. 文档体系

- 三层：`START_HERE.md`（入口 + 当前状态）→ `README.md`（详细）→ `docs/`（专题深读）。
- 固定文件名全大写：`README.md`、`START_HERE.md`、`LICENSE`；不使用小写 readme.md。
- 根目录只保留 `README.md`、`AGENTS.md`、`LICENSE`、`.gitignore`、`.gitmodules`、`.qoder/`、编号项目目录与公共底座；其余工作区级文档一律进 `docs/`。
- 项目 `docs/` 内命名 `NN-主题.md`（01、02…顺延）；已有文档不改名以免断链。
- **新增专题文档后的挂载动作**：①挂入该项目 `START_HERE.md` 的文档索引；②建立相关文档交叉引用；③AGENTS.md 与根 README 均**不登记**（前者只管规则，后者只索引到 START_HERE 层）。
- 技术深读文档统一体裁：**《XX架构与关键技术解析》**。架构与关键技术写在一篇里，不再分设两篇。
- 长文档（约 6+ 节）在头部引文块后加「## 目录」段；中文锚点按 GitHub 规则逐条对照实际标题生成（小写、空格转连字符、标点删除**不补**连字符，如 `2：GUI`→`2gui`、`录制 + 产物校验`→`录制--产物校验`）；修改被目录引用的标题时必须同步锚点。
- **数学公式**：项目 Markdown 文档统一用 GitHub 兼容分隔符——行间公式 `$$...$$`、行内公式 `$...$`；禁止纯 LaTeX 的 `\[...\]` / `\(...\)`，否则 GitHub Web 预览无法渲染。
- 状态徽标三档：✅ 已验证/可运行；🟡 基础可用/部分验证；⚠️ 暂未验证/环境待定。状态反映**项目自身成熟度**，换机复现需重建环境。
- 状态信息**只收敛两处**：项目 START_HERE 状态行 + 根 README 状态列。项目自有 README 只描述用途，不写验证状态（三处同步必漂移）。
- 每个验证阶段写清：目的、命令、场景、判据、坑总结。

## 4. 资产与环境约定

- **模型权重**：统一软链到 `models/`（指向 `~/.cache/modelscope`、`~/.cache/huggingface`），本地源码离线加载，不依赖 `trust_remote_code` 联网。（本机公共 `models/` 待建；各项目内 `models/` 软链 + README 索引已按 §7 执行）
- **数据集**：`datasets/` 只放位置索引；实体数据（lerobot v2 格式等）留各项目内。
- **仿真资产**：`assets/mujoco/mujoco_menagerie` 机器人模型库，各项目引用不复制。
- **验证阶梯**（模型复现类工作）：单步推理 → 官方 benchmark → 自定义仿真闭环，前一阶通过才进下一阶。
- **复现对齐红线**：坐标系、四元数顺序、归一化统计、动作空间（EE/关节）、单位与夹爪极性——每一处约定都要与源实现核对。

## 5. Agent 行为约定

- **上游子模块不改源码**；兼容问题在封装层（shim）解决；装源码包用 `--no-deps`，保护已验证的 torch/CUDA 栈。
- 外部仓库一律不向其内部写文件、不动其 git 状态。
- **不可逆操作**（删除、覆盖、强推）先确认；改重要文件前留副本（可放 `.git/` 下如 `.git/restructure-backup/`，不污染工作区）。
- **git 提交**：commit message 先经用户确认（常规整理类任务可直接提交后汇报）；本机已配置提交身份，无需一次性 `-c user.name`；提交用 pathspec 限定范围（注意 CWD 在子目录时 pathspec 相对解析）；**提交后必须核对新 hash 与暂存区状态**，不能只看 `git log` 回显。
- **大文件**：视频、权重、数据集、运行产物不入库；训练 checkpoint 只保留关键节点（如首/峰/末）。
- **文档与实测同步**：验证完成后立即更新 START_HERE 状态行与根 README 状态列；实测数据标注时间与来源，与推测明确区分（标「实测」/「待核」）。

## 6. git 与子模块细则

- 子模块 URL 统一使用 https；`.gitmodules` 里 submodule section 改名与目录改名**同步进行**。
- `.gitignore` 分层：根 `.gitignore` 管全局规则，各项目目录一份管项目特有规则；**带目录名前缀的规则在目录改名时必须同步**；历史性注释不改。
- `.gitmodules` 与根 README 的条目均按数字编号顺序维护。

## 7. 新增 submodule 检查清单

新增一个子项目目录（即新增一个 submodule）时，必须逐项检查以下 4 类内容。下文以 `100-openVLA` 为例。

> **主体应用型例外**：若第三方库是项目的主体应用（如 `200-video` 的 ComfyUI——启动命令、
> .venv、权重软链都挂在它内部），允许 submodule 放根级、权重索引写入应用文档
> （miniMax/README.md §4），不必强行迁到 `repos/` 前缀、也不必新建 models/；其余检查项
> （.gitignore、子 submodule gitlink）仍然适用。

### 7.1 子 submodules（子项目内部嵌套的第三方仓库）

- 子项目根目录应存在 `.gitmodules`，逐条核对 path 与 url（**HTTPS**，不用 SSH）
- 确认每个子 submodule 的 gitlink（mode `160000`）已提交进子项目的 git index：

  ```bash
  cd 100-openVLA
  git ls-files --stage repos/          # 应看到 160000 gitlink 条目
  git submodule status                 # 无异常即注册成功
  # 若 gitlink 缺失（目录直接 clone 的场景），手动注册：
  # git add .gitmodules repos/LIBERO repos/openvla && git commit
  ```

- 100-openVLA 实例：`repos/LIBERO`（官方 LIBERO）、`repos/openvla`（fork 仓库），gitlink 随 init commit 入库

### 7.2 .gitignore

子项目自带 `.gitignore`（不要把这些规则放进 ws 根 .gitignore），至少覆盖：

| 类别 | 规则 | 100-openVLA 实例 |
|---|---|---|
| 虚拟环境 | `.venv/` | uv 创建于项目根 |
| 生成产物 | `outputs/`、`logs/` | rollout 视频、评测日志 |
| Python 缓存 | `__pycache__/`、`*.pyc` | — |
| 实验跟踪 | `wandb/` | 训练 run 本地记录 |
| 模型软链 | `models/*` + `!models/README.md` | 只保留 README，软链不入库 |

- 验证：`git check-ignore -v .venv outputs logs wandb`
- 若 `.venv` 曾被跟踪需 `git rm -r --cached .venv`；报 "did not match any files" 说明从未被跟踪，属正常

### 7.3 models（模型权重目录）

- 权重不入 git。用**软链**指向 ModelScope 缓存（国内首选 ModelScope），且必须链到 `snapshots/master/` 层级（`from_pretrained` 需要 config.json 直接可见）：

  ```bash
  mkdir -p models
  ln -sfn ~/.cache/modelscope/models/zixiaoBios--openvla-7b/snapshots/master models/openvla-7b
  ```

- 必须提交一份 `models/README.md` 索引：软链名 ↔ ModelScope 仓库 ↔ 用途 ↔ unnorm_key，附软链重建命令与 `snapshot_download` 下载命令。软链是绝对路径、仅本机有效，换机器后照 README 重建
- 100-openVLA 实例：`models/openvla-7b`（base / `bridge_orig`）、`models/openvla-7b-finetuned-libero-spatial`（微调 / `libero_spatial`）

### 7.4 scripts（脚本路径引用）

全局检索并清理旧路径引用，统一走「项目内 `models/` 软链」：

```bash
grep -rn "ws/models\|parent\s*/\s*[\"']models\|\$HOME/ws\|~/ws" scripts/ docs/ START_HERE.md
```

- `Path(__file__).resolve().parents[1] / "models"`（项目根推导），禁止 `parents[2]`（指到 ws 根）与硬编码绝对路径；shell 脚本用 `$(dirname "$0")/..` 推导项目根
- YAML 配置中的模型路径写 `null`，回退到代码内置默认，避免配置文件里出现绝对路径
- docstring/注释/文档示例里的路径同步更新
- 100-openVLA 实例：曾统一修复 6 个文件（`01/02/03/04/06` 脚本、`sim/config.py`、`config/demo_predict_action.yaml`）

### 7.5 注册到 ws 主仓库

```bash
cd ~/ws
git submodule add https://github.com/<user>/<repo>.git <目录名>
# 目录已存在时 git 会复用："Adding existing repo at '<目录名>' to the index"
git commit -m "chore: 新增 <目录名> submodule"
```

## 8. Qoder 扩展（.qoder/，本机待建）

- 规则放 `.qoder/rules/`（`user-profile.md` 为 `trigger: always_on` 身份设定，每次对话自动加载）；只跟踪 rules 与 skills，其余 `.qoder/` 本地状态忽略。
- skill 放 `.qoder/skills/<name>/SKILL.md`，名字全小写 kebab-case、动词开头；索引登记在 `.qoder/skills/README.md`。
- 跨项目复用的 skill 从 `~/.qoder/skills/<name>` 软链到本仓库源文件，只维护一份；同名时项目级优先。

## 9. 快速索引

| 要做什么 | 去哪看 |
|---|---|
| 找项目、看状态 | 根 [README.md](README.md) |
| 跑某个项目 | 该项目 `START_HERE.md` |
| 建新项目 | 本文 §1 编号规则 + §2 骨架 |
| 新增 submodule | 本文 §7 检查清单 |
| 写技术深读文档 | 本文 §3（统一体裁《XX架构与关键技术解析》） |
| RTX 5090 环境 | 根 [README.md](README.md) 环境段 + `scripts/` |
| 目录重组历史 | 原工作区 `docs/ws-restructure-plan.md`（待迁移） |
