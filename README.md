# Lilith · 莉莉丝

**Your Personal Mystic · 你的 AI 私人占卜师**

![莉莉丝的早期角色概念图：月窗下，莉莉丝在烛光照亮的桌前举起一张牌](assets/lilith-diviner.png)

> 「上次你说，想先把作品给三个人看。后来呢？」

我们希望，第一次来找莉莉丝时，你可以带着一个还没想清楚的问题，抽三张牌，听听不同的解释。下一次来，你可以从自己愿意留下的那一页继续聊。你也可以告诉她：「上次你理解错了。」

**目前可以使用的是 [Lilith Diviner](SKILL.md)，一个中文 Agent Skill。** 上面的对白是未来产品的设计示例，封面是概念图。沉浸式占星室、跨会话记忆和独立客户端仍在规划中，尚无在线演示或安装包。

[安装现有 Skill](docs/skill-guide.md) · [阅读产品设计](docs/product-design.md) · [查看示例输出](examples/README.md) · [参与讨论](https://github.com/Erfan817/lilith-diviner/issues)

## 为什么从塔罗开始

「我该不该继续做这个项目？」往往比「介绍一下你自己」更容易开口。塔罗给了双方一个可以共同观察、质疑和重新解释的对象。牌由程序抽取，解释可以被推翻，决定留给提问的人。

我们正在规划一位有固定性格、能使用工具、也知道何时该收起牌的私人占卜师。第一版想验证三件事：

- **一桌牌**：洗好后整副牌的顺序就固定下来。你点中哪一张，翻开的就是哪一张，模型不能为了故事好听而换牌。
- **一本手稿**：只记下你确认过的内容。下次谈起同一件事时，可以翻回原页，看到当时的想法和后来发生的事。
- **一间占星室**：当莉莉丝真的在查资料、翻记录时，你能看见她在做什么。即使不相信占卜，也能享受这段交流和卡牌本身的美感。

首个原型建议先验证桌面横屏的 Web 体验，再决定是否打包 Windows 客户端。手机端、实时语音和完整原创动态牌组不在首轮交付范围。详见[产品设计与原型验收标准](docs/product-design.md)。

## 现在就试试

已安装 [Skill](docs/skill-guide.md) 后，可在支持读取技能文件、执行 Python 的 AI 宿主中直接说：

```text
召唤莉莉丝
抽三张牌，聊聊我该继续打磨作品，还是先给朋友看。
我不认同第二张牌的解释。能换个角度，不重新抽吗？
```

只想看看抽牌结果？在仓库根目录用 Python 3.10+ 运行以下命令。塔罗只用标准库，无需 API Key。命令行返回牌面 JSON，不会启动聊天或生成 AI 解读。

```bash
python scripts/lilith.py doctor --module tarot
python scripts/lilith.py tarot --spread three
```

日常抽牌使用系统随机源。要复现实验，可以额外指定 `--seed 42`，并与[固定种子示例](examples/tarot-seeded.json)对照。问题不参与抽样，无需把私人对话传入命令行。

### 现有 Skill 的能力与边界

| 模块 | 现在能做什么 |
|---|---|
| [塔罗](references/tarot/cards.md) | 78 张 RWS 牌、[六种牌阵](references/tarot/spreads.md)、正逆位、均匀无放回抽样。提供牌义，不附整套牌图。 |
| [八字](references/bazi/workflow.md) | 四柱、交节、时区与夏令时、起运、大运和流年。未知时刻保留候选，不补造出生时间。 |
| [西方占星](references/astrology/coverage.md) | 热带黄道十天体、四轴、主要相位、整宫与等宫；生时未知时提供当日范围。 |
| [紫微斗数](references/ziwei/workflow.md)与[奇门遁甲](references/qimen/workflow.md) | 解读用户提供的可信外部盘，暂不自动排盘。 |
| [本地报告](docs/reporting.md) | 导出塔罗和已知生时基础星盘的自包含 HTML/SVG 报告。 |

独立产品首版只聚焦塔罗。已有 Skill 继续保留其他体系的工具和资料。

## 隐私与使用边界

本地计算默认离线，不代表 AI 宿主的对话也在本地处理。请先了解宿主的模型服务和日志策略。分享报告默认隐藏原始问题和出生资料，但派生信息仍可能泄露隐私；Windows 文件权限取决于父目录和文件 ACL。请保存到私人目录，分享前预览。

Lilith 用于文化学习、娱乐与自我反思。可核验的是抽牌和计算过程，不是对未来的预测。不要用占卜替代医疗、法律、投资或其他高风险决定。

## 参与开发

- [Skill 安装、命令行与开发验收](docs/skill-guide.md) · [对话与工具协议](SKILL.md) · [人格边界](references/common/persona.md)
- [来源与验证规范](docs/validation-spec.md) · [八字资料审计](docs/bazi-reference-audit.md) · [模型行为评测](evals/README.md)
- 欢迎提交可复现的问题、跨宿主测试和来源修订。请用合成数据，不要提交真实生日、私人对话、密钥或个人报告。喜欢这个方向，欢迎给仓库点个 Star。

代码和原创整理采用 [MIT](LICENSE)。第三方组件、资料与封面另有权利及署名要求，见 [NOTICE.md](NOTICE.md) 和 [LICENSES/](LICENSES/)。
