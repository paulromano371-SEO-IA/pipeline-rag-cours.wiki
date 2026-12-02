# ▶️ Démarrage dans Claude Desktop

Une fois l'[installation](Installation) terminée :

| # | Action |
|:-:|---|
| 1 | Ouvrir **Claude Desktop**, onglet **Code**. |
| 2 | Ouvrir le dossier `pipeline-rag-cours` (celui qui contient `.claude/`) comme répertoire de travail. |
| 3 | Rien à configurer : les skills de `.claude/skills/` apparaissent en tapant `/`, et les hooks de `.claude/settings.json` s'appliquent tout seuls. |
| 4 | Déposer le(s) pdf source(s) dans `corpusdedepart/` (à créer si besoin). |
| 5 | Lancer le pipeline dans la conversation : `/ragpipeline` |

Tu peux aussi avancer étape par étape : `/cours-condense`, `/rag-extraction`, etc. (voir le [menu](Home#-les-16-commandes)).

## 🐍 Pas besoin d'activer le venv

Les scripts appellent directement `.venv-rag/Scripts/python.exe`. Deux garde-fous évitent les erreurs :

- `_rag_lib/venv_guard.py` relance automatiquement un script lancé par erreur avec le Python système ;
- le hook `.claude/hooks/block_system_python.py` refuse ces commandes.

## 🛡️ Garde-fous automatiques

| Règle | Hook | Pourquoi |
|---|---|---|
| Pas d'exécution en arrière-plan des étapes 1 à 7 | `block_rag_background.py` | Plusieurs étapes appellent `claude -p` : des appels concurrents provoqueraient des timeouts ou corrompraient les bases partagées (Chroma, Kuzu). |
| Pas de délégation à un sous-agent de la lecture de `pivot.md` | `block_rag_extraction_subagent_read.py` | Même exigence de déterminisme. |

> ⚠️ `rag_data/` centralise l'état de tout le corpus (base vectorielle et graphe communs) : **ne jamais le supprimer, même partiellement**.

---

⬅️ [Installation](Installation) · ➡️ [📂 Organisation des données](Organisation-des-donnees)
