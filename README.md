# Claude Code Skills Share

分享实用的 Claude Code Skills。

## Skills 列表

### buddy-reroll

更换 Claude Code 的 buddy 宠物，支持选择任意物种并刷到 legendary 级别。

**功能：**
- 列出 18 种宠物供选择
- 自动刷 legendary 级别 userID
- 更新配置文件

## 安装方法

```bash
# 1. 克隆仓库
git clone https://github.com/JohnnyHua/claude-skills-share.git

# 2. 复制 skill 到 Claude Code skills 目录
mkdir -p ~/.claude/skills/buddy-reroll
cp claude-skills-share/buddy-reroll/SKILL.md ~/.claude/skills/buddy-reroll/

# 3. 复制脚本到 home 目录
cp claude-skills-share/buddy-reroll/buddy-reroll-bun.js ~/buddy-reroll-bun.js

# 4. 确保安装了 Bun（如果没有）
# macOS: brew install bun
# 其他: curl -fsSL https://bun.sh/install | bash
```

## 使用方法

```bash
# 在 Claude Code 中输入
/buddy-reroll
```

然后按照提示选择你想要的宠物物种即可。

## 注意事项

1. **必须使用 Bun** 运行脚本（Node.js hash 结果不同）
2. **需要 OAuth Token** - 先运行 `claude setup-token` 获取
3. **会备份配置** - 操作前自动备份 ~/.claude.json

## 可选宠物

| 序号 | Emoji | 物种 | 中文名 |
|------|-------|------|--------|
| 1 | 🐤 | duck | 鸭子 |
| 2 | 🦆 | goose | 鹅 |
| 3 | 🫧 | blob | 泡泡 |
| 4 | 🐱 | cat | 猫 |
| 5 | 🐲 | dragon | 龙 |
| 6 | 🐙 | octopus | 章鱼 |
| 7 | 🦉 | owl | 猫头鹰 |
| 8 | 🐧 | penguin | 企鹅 |
| 9 | 🐢 | turtle | 乌龟 |
| 10 | 🐌 | snail | 蜗牛 |
| 11 | 👻 | ghost | 幽灵 |
| 12 | 🦎 | axolotl | 蝾螈 |
| 13 | 🦫 | capybara | 水豚 |
| 14 | 🌵 | cactus | 仙人掌 |
| 15 | 🤖 | robot | 机器人 |
| 16 | 🐰 | rabbit | 兔子 |
| 17 | 🍄 | mushroom | 蘑菇 |
| 18 | 🐱 | chonk | 胖猫 |

## 稀有度

| 稀有度 | 概率 |
|--------|------|
| ★ common | 60% |
| ★★ uncommon | 25% |
| ★★★ rare | 10% |
| ★★★★ epic | 4% |
| ★★★★★ legendary | 1% |

---

*基于 Claude Code 2.1.89+ 版本分析*