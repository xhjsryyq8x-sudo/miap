---
name: ajouter-actif
description: Ajouter, retirer ou modifier un actif suivi par market_agent (action, indice, crypto, matière première) dans agent/market/universe.py, en vérifiant le symbole de la source de données, la présence sur eToro et le levier. À utiliser quand on demande « ajoute/surveille/retire telle action ou crypto ».
---

# Ajouter ou retirer un actif

## 1. Identifier l'actif
- **Crypto** : source `binance`, symbole en `USDT` (ex. `ADAUSDT`), `realtime=True`. Vérifier qu'il existe :
  `curl -s "https://api.binance.com/api/v3/ticker/price?symbol=ADAUSDT"`
- **Action, indice, matière, taux** : source `yahoo`, ticker Yahoo (`^GSPC`, `GC=F`, `MC.PA`...).
  Places non américaines : `has_1m=False` (pas de bougies 1 min fiables, retard 15-20 min).

## 2. Vérifier eToro (si l'actif doit recevoir des signaux)
- Si l'outil MCP eToro est disponible (`get-instruments-overview`), l'utiliser pour confirmer que l'instrument existe et son nom.
- Sinon, demander à l'utilisateur de vérifier sur etoro.com/markets.
- Levier maximum particulier eToro Europe : **x5 actions CFD**, **x20 grands indices**, x2 cryptos. Ne jamais l'inventer.
- Mettre à jour `ETORO` et la date `ETORO_CHECKED` si la vérification est refaite.

## 3. Modifier `agent/market/universe.py`
- Crypto → liste `CRYPTOS` ; indice/devise/matière/taux → `TRADITIONAL` ; action tech → `_STOCKS` (tuple `(ticker, nom)`), dans la bonne catégorie commentée.
- La clé (`key`) doit être unique et courte (elle sert dans `analysis <CLÉ>`).
- Si l'actif doit recevoir des opportunités, vérifier qu'il figure dans `SIGNAL_KEYS`.

## 4. Contrôler
```bash
.venv/bin/python -m unittest discover -s tests
.venv/bin/python -m agent.main data-check      # la nouvelle source répond
```
Puis relancer l'agent. Au premier passage ~600 bougies par intervalle sont téléchargées ; `coverage` montre l'avancement.
Le test des règles est relancé automatiquement quand la liste change.

## 5. Mettre à jour README.md
La liste des instruments y est recopiée : la garder identique.
