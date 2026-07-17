# he-yi-wei.SKILL

何意味 / 什么意思 — 解释术语、代码、报错含义的 agent skill。默认只解释，用户明确要建议时才给建议。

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
