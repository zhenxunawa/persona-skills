# persona-skills

把 QQ 聊天记录蒸馏成可调用的语气技能。每个文件夹是一个人，里面有两版技能：

| 版本 | 目录 | 做法 | 用途 |
|---|---|---|---|
| `-gpt` | `<人>/<技能>-gpt/` | 早期六轮人工调参（结构分 + 成对盲判） | 对比基准，保留不删 |
| `-kimi` | `<人>/<技能>-kimi/` | 从零重建：重写清洗规则、全部数字现算、Kimi 逐条复核 | 推荐使用 |

两版同源同语料，但结论不同——`-kimi` 修正了旧版若干硬错误（长度、@ 率、句号规则、emoji），细节见 [v2/notes/corrections.md](../v2/notes/corrections.md)（本地仓库）。

## 语料规模（kimi 版重新清洗后的正文条数）

| 人 | 技能 | 正文条数 | 均长 | ≤6 字 | @ 率 |
|---|---|---:|---:|---:|---:|
| ZhenXun_awa | `zhenxunawa-kimi` | 44,399 | 7.9 | 54% | 11.5% |
| Nahida | `nhd-kimi` | 37,247 | 10.6 | 43% | 24.7% |
| xhg0322 | `xhg-kimi` | 17,419 | 8.5 | 48% | 18.9% |
| Sigewinne(群) | `sigewinne-group-kimi` | 13,704 | 8.3 | 50% | 9.8% |
| liangmiQwQ | `liangmi-kimi` | 10,275 | 11.1 | 38% | 9.9% |
| NK_awa | `nkawa-kimi` | 9,647 | 8.5 | 51% | 12.1% |
| MikuSakura | `miku-kimi` | 3,182 | 10.9 | 48% | 3.6% |
| GoldenGlowCake | `glow-kimi` | 1,684 | 6.2 | 70% | 16.8% |
| My_sm | `mosm-kimi` | 1,249 | 5.6 | 70% | 15.6% |
| Wind | `wind-kimi` | 414 | 6.6 | 59% | 11.5% |
| Sigewinne(私聊) | `sigewinne-priv-kimi` | 1,077 | 6.7 | 58% | 0% |

每份技能按同一结构：怎么说话 → 口头禅（带实测次数）→ 长度与场景 → 知识边界 → 原话证据 → 自检。所有百分比都能从语料复算，末尾的原话可以直接 grep 回原文核对。

## 安装

```bash
./install.sh --kimi    # 装 kimi 版（推荐）
./install.sh --gpt     # 装 gpt 版
./install.sh --all     # 两版都装，名字带后缀不会冲突
./install.sh xhg       # 只装某一个人（两版都装）
```

装完用 `/zhenxunawa-kimi`、`/nhd-gpt` 这种带后缀的名字调用。

## 同步

技能在本机 `$DSH_HOME/skills/` 和这个仓库之间来回同步：

```bash
./sync.sh status    # 看哪边新
./sync.sh push      # 本机 → 仓库
./sync.sh pull      # 仓库 → 本机
./sync.sh auto      # 哪边新同步哪边
./sync.sh push -c   # push 完顺手 commit + 推 GitHub
```

## 目录约定

```
<人>/
├── README.md          人物小传 + 数据 + 特征摘要
└── <技能名>/SKILL.md   技能本体（目录名必须等于 frontmatter 的 name）
```

## 怎么再做一个

1. 导出聊天记录，本地跑 OCR / 清洗，**语料不进仓库**
2. 看统计：均长、标点习惯、高频句、@ 比例、疑问句式
3. 按 SKILL.md 的结构写：说话方式硬规则 → 口头禅表 → 场景模板 → 知识边界 → 降级规则 → 示例 → 不要做
4. 拿留出的对话盲测，能认出是谁就算过

## 注意

仓库里只有技能正文，没有聊天记录。原始语料留在本机，不提交、不推送。

