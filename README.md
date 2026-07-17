# he-yi-wei.SKILL

何意味 / 什么意思 — 解释术语、代码、报错含义的 agent skill。

## 特色

- **默认只解释**：问「这是什么意思」时，只输出解释，不主动塞建议。
- **建议需显式触发**：只有用户说「怎么处理」「怎么办」「how to fix」等，才进入解释 + 建议模式。
- **不用黑话**：解释里不出现「第一性原理」「奥卡姆剃刀」等术语；用户自己提到时才点名。
- **拿不准先查证**：遇到新词、报错、版本相关术语，先用当前可用的搜索/联网工具查一遍，再附来源链接。
- **中文收尾**：末尾用一句话把球踢回用户，由用户决定是否进入下一档。

## 安装

### npx skills

```bash
npx skills add rice-awa/he-yi-wei.SKILL
npx skills add rice-awa/he-yi-wei.SKILL --agent claude-code
```

### Claude Code plugin marketplace

```text
/plugin marketplace add rice-awa/he-yi-wei.SKILL
/plugin install he-yi-wei@he-yi-wei
```

## 项目结构

```
.
├── .claude-plugin/        # Claude Code marketplace / plugin manifest
├── skills/he-yi-wei/      # npx skills / agent skill 入口
└── README.md
```

## License

MIT © rice-awa
