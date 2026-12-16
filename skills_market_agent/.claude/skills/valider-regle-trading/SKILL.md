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
