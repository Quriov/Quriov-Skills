> **本仓已停止更新，只留作参考。** 最新内容已并入团队私有仓 [Quriov-Skills-Internal](https://github.com/Quriov/Quriov-Skills-Internal)，团队成员请到那里看。

# Quriov Skills

Quriov 团队的 **AI agent skill 单一来源(SoT)**。

`SKILL.md` 是跨 agent 标准 —— 同一份 skill 装到 **Claude Code / Codex / Cursor / OpenCode** 等任何支持它的 agent 都能用,**不依赖任何插件或 marketplace**(那些只服务单一工具)。

## 安装

```bash
npx skills add Quriov/Quriov-Skills -g --all
```

只装其中几个(⚠ 多个 skill 要**重复 `-s`**,逗号分隔不识别):

```bash
npx skills add Quriov/Quriov-Skills -g -a '*' -s handoff -s deep-intent-analysis
```

只装检查点 + 交接(岗位团队用):

```bash
npx skills add Quriov/Quriov-Skills -g -a '*' -s team-checkpoint -s team-handoff
```

先看有哪些、不装:

```bash
npx skills add Quriov/Quriov-Skills --list
```

- `-g` = 装到用户级(所有项目可用),不加则装到当前项目
- `-a '*'` = 装到本机检测到的所有 agent;不加 `-a` 会自动探测并让你选

## 更新

```bash
npx skills update -g
```

每个 skill 顶部都有 `<!-- <name>-skill-rev: <日期> -->` 版本锚点。想确认自己拿到的是哪一版:

```bash
grep -o '<!-- handoff-skill-rev: [^ ]* -->' ~/.agents/skills/handoff/SKILL.md   # 锚定注释形状,恰好 1 行;裸 grep 会命中讲锚点的说明行
```

日期 ≥ 你预期的更新日 = 拿到了。

## Skills

### 开发协作

| Skill | 干什么 |
|---|---|
| `handoff` | 收尾长 session:产出结构化交接文档 + 下个 session 的接班 prompt。含 live-verify(不信 memory 自报)、逐字用户信号提取、memory hygiene、self-lint 防虚报完成 |
| `team-checkpoint` | 检查点:压缩对话前把岗位现场按七类必留写成文件并贴进对话,压后逐项对拍。与 `team-handoff` 配对,适合按岗位目录协作的 AI 团队(Codex / Claude Code 通用,不依赖 git) |
| `team-handoff` | 交接:换会话或换人时以检查点为前半写交接文件和接班开场白。`handoff` 的轻量、岗位目录版 |
| `deep-intent-analysis` | 动手前做三层意图分析(表面→直接→深层)+ 举一反三,拿到范围确认再写代码 |

## 迁移说明

本仓原名 `ai-dev-toolkit`,已改名 `Quriov-Skills`(GitHub 会自动重定向旧链接)。

以下两个独立仓的内容已并入本仓并归档,不再单独维护:

| 旧仓 | 现在在哪 |
|---|---|
| `Qin-C/claude-handoff-skill` | `skills/handoff` |
| `Qin-C/deep-intent-analysis` | `skills/deep-intent-analysis` |

社媒读 / 发那一组 skill(`reddit-*` / `x-*` / `youtube-*` / `bili-research` / `xhs-research`)已迁出本仓 —— 它们依赖 Quriov 自有的服务器环境与登录态,外部装了也跑不通,现在只在团队内部仓维护。

同时移除了早已过时的 `rules/` `hooks/` `commands/` `install.sh`(内容仍在 git history 里)。
skill 分发不再用 `install.sh` 人肉复制,统一走上面的 `npx skills`。

## License

MIT
