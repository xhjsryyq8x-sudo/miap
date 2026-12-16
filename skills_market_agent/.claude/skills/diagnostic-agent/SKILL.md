---
name: diagnostic-agent
description: Diagnostiquer market_agent sur le Mac mini quand il ne répond plus, n'envoie plus de messages Telegram, plante, a des données en retard ou après un redémarrage. Donne l'ordre des vérifications (launchd, journaux, status, data-status, trousseau, réseau) et les corrections. À utiliser pour « l'agent ne marche plus », « plus d'alertes », « erreur », « données en retard ».
---

# Diagnostic de l'agent sur le Mac

Toutes les commandes se lancent dans le dossier `market_agent`.

## 1. L'agent tourne-t-il ?
```bash
launchctl print gui/$(id -u)/com.mouss.marketagent | grep -E "state|pid|last exit"
launchctl print gui/$(id -u)/com.mouss.marketagent.watchdog | grep -E "state|last exit"
.venv/bin/python -m agent.main status
```
Non chargé → relancer `./install.sh` (il ne redemande pas le token s'il est déjà dans le trousseau).

## 2. Lire les journaux
```bash
tail -n 100 ~/Library/Logs/MarketAgent/agent.log
grep -iE "error|exception|traceback" ~/Library/Logs/MarketAgent/agent.log | tail -20
```
Ne jamais copier un token dans une réponse ; s'il apparaît, le signaler (c'est un bug : il doit être masqué).

## 3. Telegram
```bash
.venv/bin/python -m agent.main test-telegram
.venv/bin/python -m agent.setup_secrets --check
```
Échec → trousseau refusé (choisir « Toujours autoriser ») ou token révoqué (refaire `setup_secrets`).
Rien reçu mais pas d'erreur → l'anti-doublon a pu bloquer (cooldown 1 h).

## 4. Données
```bash
.venv/bin/python -m agent.main data-check     # chaque source répond ?
.venv/bin/python -m agent.main data-status    # âge des données par actif
.venv/bin/python -m agent.main coverage
```
- FERMÉ = marché fermé, pas une panne.
- HTTP 429 Yahoo = limite de débit : pause automatique 5-10 min, rythme réduit 6 h. Rien à faire.
- Yahoo n'est pas une API officielle : si un format change, corriger `agent/market/providers.py` uniquement.

## 5. Après redémarrage du Mac
L'agent démarre à l'ouverture de session (le trousseau l'exige). Vérifier Réglages Système > Utilisateurs et groupes > Connexion automatique. Le Mac en veille manuelle ou éteint = aucune alerte possible.

## 6. Base SQLite
`~/Library/Application Support/MarketAgent/agent.db` — lire avec `sqlite3` en lecture seule (`-readonly`) ; ne pas supprimer de table pendant que l'agent tourne.

Terminer par un résumé : cause trouvée, correction faite, ce qui reste à vérifier.
