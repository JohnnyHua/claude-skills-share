---
name: buddy-reroll
description: 更换 Claude Code 的 buddy 宠物，支持选择任意物种并刷到 legendary 级别
version: 1.0.0
author: hqc
---

# Buddy Reroll - 更换你的 Claude Code 宠物

## 功能说明

此 skill 用于更换 Claude Code 的 buddy 宠物。通过生成特定的 userID，可以获得指定的物种和稀有度。

## 宠物列表（18种）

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

## 稀有度说明

| 稀有度 | 概率 |
|--------|------|
| ★ common | 60% |
| ★★ uncommon | 25% |
| ★★★ rare | 10% |
| ★★★★ epic | 4% |
| ★★★★★ legendary | 1% |

## 执行流程

### Step 1: 显示宠物列表并让用户选择

向用户展示完整的宠物列表（带 emoji 和序号），使用 AskUserQuestion 让用户选择序号。

### Step 2: 备份当前配置

```bash
cp ~/.claude.json ~/.claude.json.backup-full
```

### Step 3: 运行刷 userID 脚本

需要使用 Bun 运行以下脚本（已保存在 ~/buddy-reroll-bun.js）：

```javascript
#!/usr/bin/env bun
const crypto = require('crypto')
const SALT = 'friend-2026-401'
const SPECIES = ['duck','goose','blob','cat','dragon','octopus','owl',
    'penguin','turtle','snail','ghost','axolotl','capybara','cactus',
    'robot','rabbit','mushroom','chonk']
const RARITIES = ['common','uncommon','rare','epic','legendary']
const RARITY_WEIGHTS = { common:60, uncommon:25, rare:10, epic:4, legendary:1 }
const RARITY_RANK = { common:0, uncommon:1, rare:2, epic:3, legendary:4 }

function mulberry32(seed) {
    let a = seed >>> 0
    return function() {
        a |= 0; a = (a + 0x6d2b79f5) | 0
        let t = Math.imul(a ^ (a >>> 15), 1 | a)
        t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t
        return ((t ^ (t >>> 14)) >>> 0) / 4294967296
    }
}

function hashString(s) {
    return Number(BigInt(Bun.hash(s)) & 0xffffffffn)
}

function pick(rng, arr) { return arr[Math.floor(rng() * arr.length)] }

function rollRarity(rng) {
    let roll = rng() * 100
    for (const r of RARITIES) { roll -= RARITY_WEIGHTS[r]; if (roll < 0) return r }
    return 'common'
}

const TARGET = process.argv[2] || 'duck'
const MAX = parseInt(process.argv[3]) || 500000

let best = { rarity: 'common', uid: '' }
for (let i = 0; i < MAX; i++) {
    const uid = crypto.randomBytes(32).toString('hex')
    const rng = mulberry32(hashString(uid + SALT))
    const rarity = rollRarity(rng)
    const species = pick(rng, SPECIES)
    if (species === TARGET && RARITY_RANK[rarity] > RARITY_RANK[best.rarity]) {
        best = { rarity, uid }
        console.log(`found: ${rarity} ${species} -> ${uid}`)
        if (rarity === 'legendary') break
    }
}
console.log(`Best: ${best.rarity} ${TARGET} -> ${best.uid}`)
```

运行命令：
```bash
bun ~/buddy-reroll-bun.js <物种名> 500000
```

### Step 4: 更新配置文件

刷到 legendary 后，更新 ~/.claude.json：

```bash
# 写入新配置（只保留必要字段 + 新 userID）
cat > ~/.claude.json << 'EOF'
{
  "hasCompletedOnboarding": true,
  "theme": "dark",
  "userID": "<刷到的userID>"
}
EOF
```

### Step 5: 告知用户后续操作

用户需要在终端设置环境变量并重启 claude：

```bash
export CLAUDE_CODE_OAUTH_TOKEN="<用户的OAuthToken>"
claude
# 然后输入 /buddy 领取新宠物
```

## 复原方法

如果需要恢复原配置：

```bash
cp ~/.claude.json.backup-full ~/.claude.json
```

## 注意事项

1. **必须使用 Bun** 运行脚本，Node.js 的 hash 结果不同
2. **需要 OAuth Token** - 用户需要先运行 `claude setup-token` 获取
3. **备份很重要** - 操作前务必备份 ~/.claude.json
4. **SALT 可能变化** - 如果 Claude Code 版本更新改变了 SALT，脚本需要相应修改

## 快速使用

调用此 skill 后：
1. 显示宠物列表让用户选择
2. 自动刷 legendary userID
3. 更新配置
4. 提示用户后续步骤