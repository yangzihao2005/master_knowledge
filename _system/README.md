# 📦 408 考研工作台

> **范围**：计算机学科专业基础（408）
> **四科**：数据结构 · 计算机组成原理 · 操作系统 · 计算机网络
> **目标**：单窗口沉浸刷题、错题归档、AI 精批、加权重测。

---

## 🧭 目录结构

```text
📦 master_knowledge
 ┣ 📂 2.考研408/                # 408 本体
 ┃  ┣ 📂 01.数据结构/
 ┃  ┣ 📂 02.计算机组成原理/
 ┃  ┣ 📂 03.操作系统/
 ┃  ┣ 📂 04.计算机网络/
 ┃  ┗ 📂 26考研王道计算机图书电子版/
 ┣ 📂 3.复盘与题库/
 ┃  ┗ 📂 02.错题与重测库/
 ┃     ┣ 📂 408错题/            # extract_mistakes.js 归档
 ┃     ┗ 📂 抽测组卷/            # random_exam.js 生成
 ┣ 📂 _system/                   # 系统收纳仓
 ┃  ┣ 📂 Ink/                    # 408 手写草稿
 ┃  ┣ 📂 media-lib/              # 408 截图 + 画廊
 ┃  ┗ 📂 网课转写结果/            # 408 ASR 转写
 ┣ 📂 scripts/                   # 错题提取 / 随机组卷 / ASR
 ┣ 📄 Home.md                    # 启动主页
 ┣ 📄 AGENTS.md                  # AI 行为规则
 ┗ 📂 .obsidian/                 # 主题、插件、片段
```

---

## ✨ 核心能力

### 1️⃣ 408 错题归档与重测

| 脚本 | 用途 | 快捷键 |
|---|---|---|
| `scripts/extract_mistakes.js` | 扫描当前笔记的 `#错题` 区块，归档到 `408错题/` | `Ctrl+Shift+E` |
| `scripts/random_exam.js` | 从 408 错题库加权随机抽题，生成重测卷 | `Ctrl+Shift+R` |
| `scripts/run_asr.js` | 一键调用 ASR，转写 408 网课 | `Ctrl+Shift+A` |

### 2️⃣ 插件底座

| 插件 | 用途 |
|---|---|
| Ink（魔改） | 数位板手写，自动存入 `_system/Ink/` |
| PDF++ | 教材/题册精确框选截图 |
| QuickAdd | 挂载上述脚本 |
| Claudian | Vault 内 AI 助手，读取 `AGENTS.md` |
| Git | 自动备份与版本回滚 |
| Maple + Style Settings | 主主题与界面调参 |
| Dataview | 主页「最近编辑」 |
| Homepage | 启动时打开 `Home.md` |
| Image Captions | 图片题注与对齐 |
| Hider | 隐藏状态栏、滚动条等 |

### 3️⃣ 408 转写

- 原始转写：`_system/网课转写结果/`
- 408 全科：`408转写结果.txt`
- 计算机组成原理：`计算机组成原理转写结果.txt`
- 整理后的一级文档按科目放入 `2.考研408/<科目>/`

---

## 🀄 工作流

```text
看 408 网课 ──ASR──▶ _system/网课转写结果 ──AI 整理──▶ 2.考研408/<科目>/
                                      │（截图 + 时间戳）
                                      ▼
刷题 ──题号画布──▶ _system/Ink/ ──标 #错题──▶ Ctrl+Shift+E
                                      │
                                      ▼
3.复盘与题库/02.错题与重测库/408错题/ ──AI 批改──▶ 思维分叉点 + 标准解法
                                      │
                                      ▼
Ctrl+Shift+R 加权组卷 ──▶ 抽测组卷/ ──二刷──▶ #已攻克 / #顽固错题
```

---

## 🖼️ 图片与文件规则

- 新粘贴图片：当前笔记同目录 `assets/`（已设置 `./assets`）
- 408 网课/PDF 截图：`_system/media-lib/picture/`
- 文件树中用 CSS 隐藏 `assets/`
- 图片题注：`![[图片名.png|题注|center|300]]`
- 批量整理前先 `git commit`
- 不要把 `assets` 改成 `.assets`

---

## 🔐 发布前检查

- `scripts/.env`、`scripts/*.log`、`scripts/.bili_cache.json` 不入库
- `1.考研数学/`、`4.英语/`、`B站收藏夹.md`、`经济记录.md` 等非 408 内容已移出库
- `*.pdf` 体积较大，默认不入 Git；需要备份请整库复制或使用归档目录

---

## 🧾 归档说明

非 408 内容已移到：

```text
D:\Projects\05_notes\_master_knowledge_archive_20261206
```

包含数学、英语、B站、经济记录、择校、数学手稿/截图、无关脚本等。需要恢复时，把对应目录移回本库即可。
