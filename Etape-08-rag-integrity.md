# 🔍 `/rag-integrity`

![famille](https://img.shields.io/badge/famille-Qualité-8250df) ![étape](https://img.shields.io/badge/Étape%208%20%2F%2015-grey) [![code](https://img.shields.io/badge/code-.claude%2Fskills%2Frag--integrity-black?logo=github)](https://github.com/paulromano371-SEO-IA/pipeline-rag-cours/tree/main/.claude/skills/rag-integrity)

| 📥 Entrée | 📤 Sortie | 🤖 Appels `claude -p` |
|---|---|---|
| Graphe Kuzu | Rapports dans `rag_data/audit/` | Oui |

> Vérifie la qualité du graphe de concepts commun à tout le corpus et signale les erreurs à corriger.

## À quoi ça sert

- Elle mesure l'état du graphe : volumes par pdf, concepts très présents, alias suspects, doublons.
- Elle repère les cas ambigus : une fusion faite à tort, un concept trop générique, deux concepts identiques jamais fusionnés.
- Elle fait juger chaque cas par Claude, à partir d'extraits de texte réels, et ne signale un problème que si les extraits le montrent.
- Elle te livre la liste des vrais problèmes, avec la raison donnée pour chacun.
- Elle ne fait pas partie de `/ragpipeline` : on la lance à la demande, par exemple après l'ajout d'un nouveau pdf, ou pour vérifier le corpus dans son ensemble.

## Comment la lancer

| Commande | Effet |
|---|---|
| `/rag-integrity` | Audite tout le corpus : rapport chiffré, puis jugement des cas ambigus par lots. |
| `--force` (en plus) | Rejuge tous les cas depuis zéro, au lieu de reprendre les verdicts déjà rendus. |

La commande ne prend aucun nom de pdf : elle porte toujours sur l'ensemble du graphe.

## Le déroulé, étape par étape

| Étape | Ce qui se passe | Ce que ça produit |
|---|---|---|
| 1. Rapport | Elle calcule les métriques du graphe et repère les cas ambigus, avec leurs extraits de texte. Aucun appel à Claude. | Un rapport lisible, affiché dans la session, et sa version exploitable. |
| 2. Jugement par lots | Claude juge chaque cas ambigu, par lots de 6 enchaînés automatiquement. Un cas signalé est rejugé une seconde fois sur des extraits plus complets pour écarter les fausses alertes. | Un verdict par cas, enregistré au fur et à mesure. |
| 3. Bilan | Elle affiche un tableau par catégorie : cas jugés, fausses alertes écartées, doutes sans verdict, vrais problèmes. | La synthèse de l'audit et la liste des vrais problèmes. |

## Où trouver le résultat

```
rag_data/audit/
├── rapport_graphe_<date>.md          rapport lisible
├── rapport_graphe_<date>.json        mêmes données, exploitables
├── rapport_graphe_<date>_audit.md    synthèse finale et vrais problèmes
├── decisions.json                    mémoire des cas déjà jugés
└── historique.json                   chiffres de chaque audit, pour comparer
```

## Si une étape échoue

Si un lot se termine en échec ou en erreur, les lots suivants ne sont pas lancés : la cause t'est rapportée. Relancer la même commande reprend là où l'audit s'était arrêté, car chaque verdict est enregistré dès qu'il est rendu.

## À savoir

- Un cas déjà jugé n'est pas rejugé tant que son contexte ne change pas : un nouveau pdf ne fait juger que les cas qui touchent ses concepts.
- Un doute reste un doute : sans preuve suffisante, le verdict est « indéterminé » et jamais une accusation.
- Pour écarter un faux signalement sans toucher au graphe, la commande `audit_accept.py` le marque comme accepté. Avec `--list`, elle liste les signalements encore ouverts.
- Un problème corrigé dans le graphe disparaît tout seul de l'audit suivant.
- Le rapport suivant affiche l'évolution depuis le précédent : le graphe s'améliore-t-il ou se dégrade-t-il ?

---

| ⬅️ [7. /rag-graphe](Etape-07-rag-graphe) | [🏠 Accueil](Home) | [9. /expressions-article](Etape-09-expressions-article) ➡️ |
|:---|:---:|---:|
