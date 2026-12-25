---
name: comvenio-beispiel
description: >
  Prüf-Fixture für validate-skills.mjs. Kein ausgelieferter Skill.
---

# Beispiel

```bash
comvenio whoami --json
comvenio action list --json
comvenio action call cai.club.03.settings --input '{}' --json
comvenio action call cai.club.11.department_import --input '{}' --json
```

Löschen braucht eine Bestätigung über `comvenio action confirm`.
Der Import (`cai.club.11.department_import`) wird noch nicht angeboten.
Die Einstellungen (`cai.club.03.settings`) werden noch nicht angeboten.
