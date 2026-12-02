# 📂 Organisation des données

```
corpusdedepart/     PDF sources (pdf d'origine)
corpuscondense/     cours condensés en français, PDF finaux
rag_data/           toutes les données générées par le pipeline
.claude/skills/     le code du pipeline (ce qui est versionné)
.claude/hooks/      garde-fous exécutés automatiquement par Claude Code
```

`corpusdedepart/`, `corpuscondense/` et `rag_data/` sont **exclus du dépôt** (données volumineuses) : aucun n'existe après un `git clone`.

| Dossier | Créé par | À faire |
|---|---|---|
| `corpusdedepart/` | Personne | À créer à la main (`mkdir corpusdedepart`) puis y déposer ses PDF. Optionnel : on peut aussi passer le chemin d'un PDF situé ailleurs. |
| `corpuscondense/` | [`/cours-condense`](Etape-01-cours-condense) | Rien. |
| `rag_data/` | Les commandes du pipeline | Rien. **Ne jamais le supprimer.** |

## 🗃️ Le contenu de `rag_data/`

```
rag_data/
├── courscondense/<slug>/   travail de /cours-condense (plan, illustrations, LaTeX)
├── work/<document_id>/     fichiers intermédiaires d'un pdf (pivot, chunks, concepts, statut)
├── db/vector/              base vectorielle Chroma commune à tout le corpus
├── db/graph/               graphe de connaissances Kuzu commun
├── audit/                  rapports de /rag-integrity
├── expressions/            rapports de /expressions-article
├── content/                articles : INDEX.md, work/<slug>/, published/
└── maillage/               bases, paires, rapports et sauvegardes du maillage
```

## 🧭 Qui écrit où ?

| Commande | Dossier principal |
|---|---|
| [`/cours-condense`](Etape-01-cours-condense) | `rag_data/courscondense/<slug>/` → `corpuscondense/` |
| [`/rag-extraction`](Etape-02-rag-extraction) à [`/rag-concepts`](Etape-06-rag-concepts) | `rag_data/work/<document_id>/` |
| [`/rag-index`](Etape-05-rag-index) | `rag_data/db/vector/` |
| [`/rag-graphe`](Etape-07-rag-graphe) | `rag_data/db/graph/` |
| [`/rag-integrity`](Etape-08-rag-integrity) | `rag_data/audit/` |
| [`/expressions-article`](Etape-09-expressions-article) | `rag_data/expressions/` |
| [`/create-content`](Etape-10-create-content), [`/modify-content`](Etape-11-modify-content), [`/optimize-content`](Etape-12-optimize-content), [`/publish-content`](Etape-13-publish-content) | `rag_data/content/` |
| [`/maillage`](Etape-14-maillage), [`/publish-maillage`](Etape-15-publish-maillage) | `rag_data/maillage/` |

---

⬅️ [Démarrage dans Claude Desktop](Demarrage-dans-Claude-Desktop) · 🏠 [Accueil](Home)
