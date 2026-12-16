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
