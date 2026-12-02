# 🧰 Outils d'analyse et d'exploration (`tools/`)

Scripts hors pipeline pour explorer ou auditer le corpus déjà ingéré.

| Script | Rôle | Modifie les bases ? |
|---|---|:-:|
| `analyze_embedder_candidates.py` | Mesure la longueur réelle du texte embeddé pour plusieurs modèles candidats, pour choisir un couple tokenizer/modèle sur données mesurées. | ❌ |
| `analyze_retrieval_coverage.py` | Pour une requête, compare la recherche vectorielle brute à `retrieval.retrieve()` et vérifie que formules, images et code d'une section remontent bien. | ❌ |
| `retrieval.py` | Module de récupération : recherche vectorielle + expansion par section (fil d'ariane) + expansion par concept via le graphe. | ❌ |
| `rag_query.py` | Interroge le RAG et affiche le résultat regroupé par document puis section. | ❌ |
| `rename_concept.py` | Change la forme canonique d'un concept du graphe (le nouveau nom doit être un de ses alias ; `--dry-run` pour simuler). | ⚠️ `rag_data/db/graph/` |
| `migrate_chunk_modalities.py` | Migration ponctuelle : ajoute `has_image` / `has_formula` aux chunks et aux métadonnées Chroma (`--apply` pour écrire, base sauvegardée). | ⚠️ |

> ⚠️ Ne pas lancer `rename_concept.py` pendant qu'une étape du pipeline tourne.

```mermaid
flowchart LR
    Q["❓ Question"] --> R["retrieval.retrieve()"]
    R --> V[("Chroma<br/>recherche vectorielle")]
    R --> S["Expansion<br/>par section"]
    R --> G[("Kuzu<br/>expansion par concept")]
    V & S & G --> OUT["📑 Passages regroupés"]
```

L'ancien `graph_quality_report.py` est devenu la commande [`/rag-integrity`](Etape-08-rag-integrity).

---

🏠 [Accueil](Home)
