# HKC Skills Manifest

Read-only манифест активных навыков Hermes Knowledge Core (HomeHolding).
Только метаданные и sha256; тела SKILL.md в этот публичный репозиторий не входят.

- Навыков: 326
- Golden commit: e46f38cc3acf

Установка (внутренняя сеть): `python hkc-skill-install.py <name>` (gateway HKC, токен read).
Проверка целостности: sha256 установленного SKILL.md == `skills[].sha256` из manifest.json.
