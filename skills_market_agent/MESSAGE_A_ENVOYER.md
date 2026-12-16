Installe 5 skills Claude Code dans ce projet market_agent.

Consignes :
1. À la racine du projet (le dossier qui contient install.sh et agent/), crée le dossier `.claude/skills/` s'il n'existe pas.
2. Pour chaque bloc <fichier chemin="..."> ci-dessous, crée le fichier à ce chemin (relatif à la racine du projet) avec EXACTEMENT le contenu entre les balises, sans rien ajouter ni retirer.
3. Ne modifie aucun autre fichier du projet.
4. Ensuite, vérifie :
   - que les 5 fichiers `.claude/skills/*/SKILL.md` existent ;
   - que chacun commence par `---`, puis une ligne `name:` identique au nom de son dossier, une ligne `description:`, puis `---` ;
   - que les tests passent toujours : `.venv/bin/python -m unittest discover -s tests`.
5. Termine par un court résumé : fichiers créés et résultat des tests.

<fichier chemin=".claude/skills/agent-marche-dev/SKILL.md">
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
</fichier>

<fichier chemin=".claude/skills/ajouter-actif/SKILL.md">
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
</fichier>

<fichier chemin=".claude/skills/valider-regle-trading/SKILL.md">
---
name: valider-regle-trading
description: Méthode obligatoire pour créer, tester ou activer une règle de trading (signal d'achat/vente, seuil, stop) dans market_agent - backtest honnête avec période de conception et période de vérification, frais eToro, comparaison à la simple détention, biais du survivant. À utiliser dès qu'on parle de nouvelle stratégie, de backtest, d'optimiser un seuil ou d'activer un signal.
---

# Valider une règle de trading avant de l'activer

Référence : `RECHERCHE.md` (étude du 15/12/2026) et `research_lab/`.

## Règles de l'étude
1. **Écrire la règle avant de regarder les résultats.** Partir d'une famille publiée (retour à la moyenne, cassure de canal...) avec ses réglages habituels. Ne pas chercher le meilleur seuil.
2. **Deux périodes séparées** : conception 2017-2022 (`DESIGN_END` dans `research_lab/lab.py`), vérification 2023-2026. La période de vérification ne sert jamais à choisir.
3. **Exécution réaliste** : entrée à l'ouverture du lendemain du signal ; stop contrôlé chaque jour, un gap au-delà du stop sort au prix d'ouverture.
4. **Frais inclus** : écart 0,15 % actions / 0,04 % indices ; frais de nuit ~10 %/an sur les achats et sur les indices (`SPREAD`, `OVERNIGHT`).
5. **Juger l'excès vs la détention** (garder l'actif le même nombre de jours), pas le gain brut : les 46 actions sont les gagnantes d'aujourd'hui (biais du survivant), toute règle d'achat y paraît rentable.
6. **Robustesse** : refaire le test avec des seuils voisins. Si un seul réglage marche, la règle est rejetée.
7. **Taille d'échantillon** : signaler clairement en dessous de ~30 trades par période.

## Critères d'activation
Excès positif sur les **deux** périodes, voisins aussi positifs (au moins en vérification), nombre de trades suffisant. Sinon : la règle reste désactivée et on le dit simplement.

## Présenter le résultat
Tableau par période : trades, % gagnants, moyenne nette, excès vs détention ; puis gain moyen, perte moyenne, durée, signaux par an, nombre de stops. Conclure par une phrase honnête (« effet réel mais modeste », « aucune valeur »).

## Si la règle est activée
- Code dans `agent/signals/` (modèle : `daily.py`, constantes en tête, dict `STUDY` avec les chiffres réels).
- Pas d'achat si le risque de krach est CRITIQUE.
- Ajouter les tests dans `tests/test_signals.py` ou `tests/test_daily.py`.
- Compléter `RECHERCHE.md` (méthode, résultats, décision) et `README.md`.
- Ne jamais présenter un résultat passé comme une garantie.
</fichier>

<fichier chemin=".claude/skills/diagnostic-agent/SKILL.md">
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
</fichier>

<fichier chemin=".claude/skills/message-telegram/SKILL.md">
---
name: message-telegram
description: Rédiger ou modifier un message Telegram envoyé par market_agent (alerte, opportunité, risque de krach, actualité, rapport) - format HTML Telegram, échappement, anti-doublon, longueur, ton prudent, chiffres au format français. À utiliser dès qu'on crée ou change le texte d'une alerte.
---

# Messages Telegram de l'agent

## Technique
- Envoyer via `TelegramNotifier.send(text, kind=..., dedupe_key=..., cooldown_s=..., html=True)` (`agent/telegram_notifier.py`).
- Mode HTML : seulement `<b>`, `<i>`, `<code>`, `<a href>`. **Toute valeur variable passe par `esc()`** (noms, titres d'actualité, erreurs).
- Longueur max ~4000 caractères (`MAX_LEN`) : une opportunité par message.
- Toujours une `dedupe_key` stable (ex. `f"signal-{key}-{setup}-{date}"`) pour éviter les doublons après redémarrage.
- Formats : `num()`, `pct()`, `euros()` de `agent/signals/format.py` (virgule décimale, vrai signe moins « − », espace avant %).

## Contenu
1. Titre court avec émoji en tête (🟢 achat, 🔴 vente, ⚠️ risque, 📰 actualité, ✅ retour à la normale).
2. Phrases courtes, en français simple, sans jargon non expliqué.
3. Indiquer le **retard de la donnée** (`delay_note` / `lag_label` de `agent/market/freshness.py`).
4. Pour une opportunité : entrée, stop, objectif ou condition de sortie, levier eToro réaliste (`suggested_leverage`), perte en € si `profil.json` contient le capital, niveau de confiance et chiffres de l'étude (`STUDY`).
5. Toujours rappeler que c'est une information, pas un ordre ; l'agent ne passe aucune opération.
6. Pas de promesse de gain, pas de « sûr », « garanti ».

## Vérifier
Ajouter un test qui construit le message et contrôle : présence des éléments clés, `esc` appliqué, longueur < 4000. Lancer `python -m unittest discover -s tests`.
</fichier>

