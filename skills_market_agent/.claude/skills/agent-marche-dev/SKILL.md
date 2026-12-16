---
name: agent-marche-dev
description: Carte du projet market_agent (agent de surveillance des marchés sur Mac mini, alertes Telegram, sans ordre eToro) et règles à respecter avant toute modification du code. À utiliser dès qu'on ajoute, corrige ou refactorise un module de l'agent (market, analysis, risk, scanner, signals, news, focus, fundamentals, advice, research).
---

# Développer sur market_agent

## Principes non négociables
1. **Surveillance et alertes uniquement.** Aucun appel qui passe, modifie ou ferme un ordre (eToro ou autre). Si une demande l'implique, le signaler et s'arrêter.
2. **Aucun secret dans le code, les logs ou les tests.** Les secrets passent par `agent/secrets_store.py` (trousseau macOS, service `market_agent`). Le token Telegram est masqué par `TelegramNotifier._redact`.
3. **Indicateurs calculés seulement sur les bougies terminées.**
4. **Messages et commentaires en français**, nombres au format français (`agent/signals/format.py` : `num`, `pct`, `euros`).
5. **Python standard + `requests` + `keyring`** pour l'agent. `numpy`/`pandas` uniquement dans `research_lab/`.

## Où se trouve quoi
| Besoin | Fichier |
|---|---|
| Commandes CLI (`run`, `status`, `scan`, `signals`...) | `agent/main.py` (ajouter le nom dans `choices` ET dans `handler`) |
| Réglages (intervalles, seuils, chemins) | `agent/config.py` (`Settings`) |
| Liste des actifs, levier eToro | `agent/market/universe.py` |
| Sources de données (Binance, Yahoo) | `agent/market/providers.py` |
| Bougies, stockage SQLite | `agent/market/store.py`, `agent/db.py` |
| Indicateurs (RSI, MACD, EMA, ATR...) | `agent/analysis/indicators.py` |
| Risque de krach | `agent/risk/` |
| Règles d'opportunité + backtest | `agent/signals/` (`daily.py` = règle indices validée) |
| Envoi Telegram | `agent/telegram_notifier.py` |
| Étude hors ligne | `research_lab/`, résultats dans `RECHERCHE.md` |

## Méthode de travail
1. Lire le module concerné et son test (`tests/test_<module>.py`) avant d'écrire.
2. Faire le plus petit changement possible ; garder le style existant (dataclasses, `log = logging.getLogger("agent.<module>")`).
3. Ajouter ou adapter un test unitaire (unittest, données synthétiques, base SQLite dans un dossier temporaire, aucun accès réseau : utiliser `unittest.mock`).
4. Lancer toute la suite depuis `market_agent/` :
   ```bash
   .venv/bin/python -m unittest discover -s tests
   ```
   (hors Mac : `MARKET_AGENT_HOME=/tmp/ma python3 -m unittest discover -s tests`). Tout doit rester vert.
5. Mettre à jour `README.md` si une commande, un seuil ou un comportement visible change.
6. Pour appliquer le nouveau code sur le Mac : `launchctl kickstart -k gui/$(id -u)/com.mouss.marketagent`.
