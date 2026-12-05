# persona-skills

把 QQ 群里的几个人蒸馏成语气技能，供 DSH 直接调用。

## 结构

```
skills-gpt-V1/     旧版：逐轮调参写出来的
skills-kimi-V2/    新版：全量清洗语料后重建的
    ├── zhenxunawa/
    ├── nhd/
    ├── xhg/
    ├── nkawa/
    ├── sigewinne-group/
    ├── sigewinne-priv/
    └── liangmi/
```

两个目录内容同源、写法不同，任选其一。每个目录下有 `SKILL.md`（语气规则）和 `README.md`（这个人是谁）。

## 人物

| 目录 | 人物 | 正文条数 | 均长 |
|---|---|---:|---:|
| `zhenxunawa` | 真寻 / ZhenXun_awa | 44,399 | 7.9 |
| `nhd` | 纳西妲蛋糕 / Nahida eat NahidaCake | 37,247 | 10.6 |
| `xhg` | xhg0322 | 17,419 | 8.5 |
| `sigewinne-group` | Sigewinne（群聊） | 13,704 | 8.3 |
| `liangmi` | 凉米 / liangmiQwQ | 10,275 | 11.1 |
| `nkawa` | NK_awa | 9,647 | 8.5 |
| `sigewinne-priv` | Sigewinne（私聊）/ 童核 | 1,163 | 7.0 |

## 用法

把某个目录整个复制到 `$DSH_HOME/skills/` 下，重启会话即可。技能名就是目录名，例如提到 `nhd` 或 `/nhd` 时触发。

语料不含在仓库里。
