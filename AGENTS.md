# AGENTS.md — ws 工作区工程约定

本工作区按「项目源 / vendor 派系」以数字前缀组织子项目，每个子项目作为 ws 主仓库的
**git submodule** 管理（见 `.gitmodules`，URL 一律使用 HTTPS 协议）。

## 新增 submodule 检查清单

新增一个子项目目录（即新增一个 submodule）时，必须逐项检查以下 4 类内容。
下文以 `100-openVLA` 为例。

> **主体应用型例外**：若第三方库是项目的主体应用（如 `200-video` 的 ComfyUI——
> 启动命令、.venv、权重软链都挂在它内部），允许 submodule 放根级、权重索引写入
> 应用文档（miniMax/README.md §4），不必强行迁到 `repos/` 前缀、也不必新建 models/；
> 其余检查项（.gitignore、子 submodule gitlink）仍然适用。

### 1. 子 submodules（子项目内部嵌套的第三方仓库）

- 子项目根目录应存在 `.gitmodules`，逐条核对 path 与 url（**HTTPS**，不用 SSH）
- 确认每个子 submodule 的 gitlink（mode `160000`）已提交进子项目的 git index：

  ```bash
  cd 100-openVLA
  git ls-files --stage repos/          # 应看到 160000 gitlink 条目
  git submodule status                 # 无异常即注册成功
  # 若 gitlink 缺失（目录直接 clone 的场景），手动注册：
  # git add .gitmodules repos/LIBERO repos/openvla && git commit
  ```

- 100-openVLA 实例：`repos/LIBERO`（官方 LIBERO）、`repos/openvla`（fork 仓库），
  gitlink 随 init commit `9da86f5` 入库

### 2. .gitignore

子项目自带 `.gitignore`（不要把这些规则放进 ws 根 .gitignore），至少覆盖：

| 类别 | 规则 | 100-openVLA 实例 |
|---|---|---|
| 虚拟环境 | `.venv/` | uv 创建于项目根 |
| 生成产物 | `outputs/`、`logs/` | rollout 视频、评测日志 |
| Python 缓存 | `__pycache__/`、`*.pyc` | — |
| 实验跟踪 | `wandb/` | 训练 run 本地记录 |
| 模型软链 | `models/*` + `!models/README.md` | 只保留 README，软链不入库 |

- 验证：`git check-ignore -v .venv outputs logs wandb`
- 若 `.venv` 曾被跟踪需 `git rm -r --cached .venv`；报 "did not match any files"
  说明从未被跟踪，属正常

### 3. models（模型权重目录）

- 权重不入 git。用**软链**指向 ModelScope 缓存（国内首选 ModelScope），
  且必须链到 `snapshots/master/` 层级（`from_pretrained` 需要 config.json 直接可见）：

  ```bash
  mkdir -p models
  ln -sfn ~/.cache/modelscope/models/zixiaoBios--openvla-7b/snapshots/master \
          models/openvla-7b
  ```

- 必须提交一份 `models/README.md` 索引：软链名 ↔ ModelScope 仓库 ↔ 用途 ↔
  unnorm_key，附软链重建命令与 `snapshot_download` 下载命令。
  软链是绝对路径、仅本机有效，换机器后照 README 重建
- 100-openVLA 实例：`models/openvla-7b`（base / `bridge_orig`）、
  `models/openvla-7b-finetuned-libero-spatial`（微调 / `libero_spatial`）

### 4. scripts（脚本路径引用）

全局检索并清理旧路径引用，统一走「项目内 `models/` 软链」：

```bash
grep -rn "ws/models\|parent\s*/\s*[\"']models" scripts/ sim/ config/
```

- `Path(__file__).resolve().parents[1] / "models"`（项目根推导），禁止
  `parents[2]`（指到 ws 根）与硬编码绝对路径
- YAML 配置中的模型路径写 `null`，回退到代码内置默认（如
  `sim.config.DEFAULT_MODEL_PATH`），避免配置文件里出现绝对路径
- docstring/注释里的示例路径同步更新
- 100-openVLA 实例：曾统一修复 6 个文件（`01/02/03/04/06` 脚本、
  `sim/config.py`、`config/demo_predict_action.yaml`），commit `fab4f4a`

## 注册到 ws 主仓库

```bash
cd ~/ws
git submodule add https://github.com/<user>/<repo>.git <目录名>
# 目录已存在时 git 会复用："Adding existing repo at '<目录名>' to the index"
git commit -m "chore: 新增 <目录名> submodule"
```
