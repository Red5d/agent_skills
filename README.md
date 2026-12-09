# agent_skills

Agent skills (SKILL.md folders) usable across agent platforms. MIT licensed — see [LICENSE](LICENSE).

## Skills

| Skill | Description |
| --- | --- |
| [`skills/clm-finetune`](skills/clm-finetune/SKILL.md) | Fine-tune CLM decision-model heads (choice/noul/score) on typed tasks: dataset format, embedding caches, training configuration, evaluation, and per-domain deployment. |
| [`skills/memegen-link`](skills/memegen-link/SKILL.md) | Generate memes via the memegen.link stateless URL API: 209+ templates, text-encoding rules, styles, custom backgrounds, and output dimensions. |

## Structure

- `skills/<name>/SKILL.md` — one folder per skill
- [`AGENTS.md`](AGENTS.md) — conventions for agents contributing to this repo
