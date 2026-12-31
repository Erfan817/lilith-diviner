# Lilith Diviner · 安装与使用

[返回首页](../README.md) · [Skill 入口](../SKILL.md) · [独立产品设计草案](product-design.md)

本文只介绍仓库中已经可以使用的 Skill 和本地 Python 工具。对话由 AI 宿主提供，命令行程序只做计算、查询和报告导出。

## 安装到宿主

需要 Git 和 Python 3.10+。选择宿主实际扫描的一个技能目录，最终文件夹必须叫 `lilith-diviner`。以下示例使用 `~/.agents/skills/`，不是所有宿主的默认目录。只做命令行试用时，放在任意工作目录下的 `lilith-diviner` 文件夹即可。

首次安装前，实际运行候选解释器，确认输出路径、版本且退出成功：

```text
python -c "import json,sys; print(json.dumps({'executable': sys.executable, 'version': list(sys.version_info[:3])}))"
```

Windows 可依次检查 `python`、`py -3`、`python3`。`Get-Command python,py,python3 -ErrorAction SilentlyContinue` 可帮助识别应用商店占位别名，`py --list-paths` 可查看多版本安装。Linux/macOS 可试 `python3`、`python`。将以下创建环境的命令替换成验证可用的启动方式；PowerShell 中带空格的路径使用 `& "路径"` 调用。已有可用的 `.venv` 时无需重建。

塔罗仅依赖标准库，只试塔罗可以跳过依赖安装，并将 `doctor` 换成 `doctor --module tarot`。八字和占星需要 [requirements.txt](../requirements.txt)。`doctor` 只检查，不会安装依赖或修改宿主环境。

### Windows PowerShell

```powershell
git clone https://github.com/Erfan817/lilith-diviner.git "$HOME/.agents/skills/lilith-diviner"
Set-Location "$HOME/.agents/skills/lilith-diviner"
python -m venv .venv
$env:PYTHONUTF8 = "1"
$env:PYTHONIOENCODING = "utf-8"
.venv/Scripts/python.exe -m pip install -r requirements.txt
.venv/Scripts/python.exe scripts/lilith.py doctor
```

### Linux / macOS

```bash
git clone https://github.com/Erfan817/lilith-diviner.git ~/.agents/skills/lilith-diviner
cd ~/.agents/skills/lilith-diviner
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python scripts/lilith.py doctor
```

### 验证宿主能否发现技能

在新会话里说「召唤莉莉丝」，再试「抽三张塔罗，聊聊团队分工」。前者只需自我介绍，后者应实际调用工具，回答与输出的牌名、位置、方向一致。只问知识不需要生日；八字和星盘按需提供资料，不知道具体时间可以直说。紫微斗数和奇门遁甲只解读可信外部盘。

不同宿主的技能发现、工具名和权限并不相同。仓库有 [Hermes 多轮流程记录](../evals/results/host-v0.2.1/summary.json)；Claude Code 和 Cursor 仍需在各自环境中验收。流程跑通不等于解读质量已通过人工评估。

## 命令行示例

以下使用合成输入，在仓库根目录运行。Windows PowerShell 将 `.venv/bin/python` 替换为 `.venv/Scripts/python.exe`。

```bash
.venv/bin/python scripts/lilith.py tarot --spread three --seed 42
.venv/bin/python scripts/lilith.py sources --module tarot --limit 3
.venv/bin/python scripts/lilith.py bazi --solar 1990-05-15 --hour 12:00 --sex 男 --as-of 2026-10-08
.venv/bin/python scripts/lilith.py astrology --datetime 2000-01-01T20:00:00 --timezone Asia/Shanghai --lat 39.9 --lon 116.4
```

`--seed` 仅用于标注清楚的可复现实验，正常使用请省略。塔罗无需传入问题；如确有需要，使用宿主文件工具写入私密 UTF-8 临时文件，再传 `--question-file`，或通过 `--question-file -` 使用标准输入。不要把用户原文拼进 shell。默认 JSON 不回显原文，`--echo-question` 仅在明确同意时使用。临时文件、命令历史和宿主日志仍可能留痕。

### 导出本地报告

先创建仅本人可访问的目录，再导出。以下为 Bash 示例：

```bash
mkdir -p private
.venv/bin/python scripts/lilith.py report --input examples/tarot-seeded.json --output private/tarot.html
```

请先预览再分享。即使隐藏了生日和地点，派生星盘仍可能反推出部分信息。`--private` 会把完整原始 JSON 放入报告，只适合私下保存。POSIX 文件权限为 `0600`，Windows 权限取决于父目录与文件 ACL。参见[报告说明](reporting.md)。

## 开发验收

在名为 `lilith-diviner` 的仓库根目录，用已激活的开发虚拟环境运行；也可将 `python` 替换为该环境的解释器路径。

```bash
python -m pip install -r requirements-dev.txt
python -m pytest tests scripts/vendor/bazi/test_pai_pan.py -q
python scripts/validate.py
python scripts/update_stats.py --check
python scripts/check_evals.py
python scripts/lilith.py doctor
```

- [CI](../.github/workflows/test.yml) 覆盖 Ubuntu、Windows 与 Python 3.10、3.12、3.13。回归范围包括历法边界、时区、输入、报告和来源契约。
- `validate.py` 检查安装目录名、Skill 元数据、文档链接和来源清单。工作树目录名不同会触发安装名校验，发布前请在正确命名的副本中验证。
- 新增或删除 Markdown、调整参考资料后，用 `python scripts/update_stats.py` 更新统计，再执行 `--check`。
- `check_evals.py` 只检查评测数据结构，不发起真实模型调用。详见[评测方法和已知局限](../evals/README.md)。
