# table-debug-skill

Codex skill collection for debugging deep-table-server customer defects.

## Skills

- `deep-table-bugfix`: reproduce, classify, and minimally fix deep-table-server customer bugs from version, customer domain, curl/API input, VPN/proxy context, and local verification evidence.

## Install

Copy the skill folder into your Codex skills directory:

```bash
cp -R deep-table-bugfix "${CODEX_HOME:-$HOME/.codex}/skills/"
```

Then invoke it in Codex:

```text
Use $deep-table-bugfix to handle this deep-table-server customer defect.
```

## Repository Layout

```text
.
├── deep-table-bugfix/
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── references/
│       ├── ai-bugfix-playbook.md
│       └── qa-bugfix-operation-guide.md
└── README.md
```

The root repository can hold additional skills later. Each skill should remain a self-contained folder with its own `SKILL.md`.
