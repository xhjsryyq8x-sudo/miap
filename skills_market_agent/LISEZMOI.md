# Skills Claude Code pour market_agent

## Installation (sur le Mac mini)
Copie le dossier `.claude` **dans le dossier `market_agent`** (à côté de `install.sh`) :

```bash
cp -R chemin/vers/skills_market_agent/.claude  ~/chemin/vers/market_agent/
```

Résultat :
```
market_agent/
├── .claude/skills/agent-marche-dev/SKILL.md
├── .claude/skills/ajouter-actif/SKILL.md
├── .claude/skills/valider-regle-trading/SKILL.md
├── .claude/skills/diagnostic-agent/SKILL.md
├── .claude/skills/message-telegram/SKILL.md
├── agent/ ...
```

Ouvre ensuite Claude Code dans `market_agent` (`cd market_agent && claude`). Les skills se chargent seuls
quand le sujet correspond ; tu peux aussi les appeler : `/diagnostic-agent`, `/ajouter-actif`...

Pour les avoir dans tous tes projets : copie plutôt `.claude/skills/*` dans `~/.claude/skills/`.

Le dossier commence par un point : dans le Finder, `Cmd + Maj + .` pour l'afficher.
