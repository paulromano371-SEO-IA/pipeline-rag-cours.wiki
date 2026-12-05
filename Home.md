<p align="center">
  <img src="https://raw.githubusercontent.com/paulromano371-SEO-IA/pipeline-rag-cours/main/images/logo.png" alt="Rag4Wordpress" width="420">
</p>

<p align="center">
  <a href="https://github.com/paulromano371-SEO-IA/pipeline-rag-cours/blob/main/LICENSE"><img src="https://img.shields.io/badge/licence-Apache%202.0-blue.svg" alt="licence"></a>
  <img src="https://img.shields.io/badge/plateforme-Windows-0078D6?logo=windows" alt="Windows">
  <img src="https://img.shields.io/badge/propulsé%20par-Claude%20Code-d97706" alt="Claude Code">
  <img src="https://img.shields.io/badge/commandes-16-1f6feb" alt="16 commandes">
</p>

<p align="center"><b>Rag4Wordpress est né de l'idée de rendre accessible l'apprentissage de l'IA.</b></p>

![](https://raw.githubusercontent.com/paulromano371-SEO-IA/pipeline-rag-cours/main/images/1ereimage.png)

## 🎯 En une phrase

Transformer des **pdf techniques complexes** en **cours condensés pédagogiques en français**, les ranger dans une **base de connaissances** (recherche vectorielle + graphe de concepts), puis en tirer des **articles web uniques** publiés sur **WordPress**.

> 💡 Le corpus est la **seule source de faits** : chaque article est rédigé à partir de ce que contiennent réellement les supports condensés, jamais de mémoire.

## Démo

https://github.com/user-attachments/assets/a3aa5ace-ee9b-4e75-a6d0-2f9c8ba0b6e1

## 🗺️ Le pipeline en un coup d'œil

```mermaid
flowchart LR
    PDF[/"📚 PDF source"/] --> A

    subgraph ING["① Ingestion — /ragpipeline"]
        direction TB
        A["1 · cours-condense"] --> B["2 · rag-extraction"]
        B --> C["3 · rag-nottext"]
        C --> D["4 · rag-chunking"]
        D --> E["5 · rag-index"]
        E --> F["6 · rag-concepts"]
        F --> G["7 · rag-graphe"]
    end

    G --> H["8 · rag-integrity"]

    subgraph CON["② Contenu"]
        direction TB
        I["9 · expressions-article"] --> J["10 · create-content"]
        J --> K["11 · modify-content"]
        K --> L["12 · optimize-content"]
        L --> M["13 · publish-content"]
    end

    subgraph MAI["③ Maillage"]
        direction TB
        N["14 · maillage"] --> O["15 · publish-maillage"]
    end

    G --> J
    M --> N
    M -. nouveaux sujets .-> I
    O --> WP[("🌐 WordPress")]
    M --> WP

```

## 🧩 Les 16 commandes

### ① Ingestion d'un pdf dans la base RAG

| # | Commande | Ce qu'elle fait | Appels `claude -p` |
|:-:|---|---|:-:|
| 1 | [`/cours-condense`](Etape-01-cours-condense) | Condense le pdf en un cours en français (PDF LaTeX, schémas originaux) | ✅ |
| 2 | [`/rag-extraction`](Etape-02-rag-extraction) | Convertit le PDF condensé en markdown « pivot » + images |  |
| 3 | [`/rag-nottext`](Etape-03-rag-nottext) | Décrit en français images, code et formules pour les rendre cherchables | ✅ |
| 4 | [`/rag-chunking`](Etape-04-rag-chunking) | Découpe en morceaux de ~400 tokens sans couper code, image ou formule |  |
| 5 | [`/rag-index`](Etape-05-rag-index) | Calcule les embeddings (`BAAI/bge-m3`, local) et indexe dans Chroma |  |
| 6 | [`/rag-concepts`](Etape-06-rag-concepts) | Extrait 3 à 8 concepts par chunk, avec leur sens dans le passage | ✅ |
| 7 | [`/rag-graphe`](Etape-07-rag-graphe) | Relie les concepts dans le graphe Kuzu commun, fusionne les doublons | ✅ |
| ⚙️ | [`/ragpipeline`](Orchestrateur-ragpipeline) | **Enchaîne les étapes 1 à 7** automatiquement | via 1, 3, 6, 7 |

### ② Qualité, contenu et publication

| # | Commande | Ce qu'elle fait | Appels `claude -p` |
|:-:|---|---|:-:|
| 8 | [`/rag-integrity`](Etape-08-rag-integrity) | Audite la qualité du graphe (à la demande) | ✅ |
| 9 | [`/expressions-article`](Etape-09-expressions-article) | Repère dans un article les sujets qui méritent leur propre article | ✅ |
| 10 | [`/create-content`](Etape-10-create-content) | Rédige un article pédagogique 100 % sourcé dans le corpus | ✅ |
| 11 | [`/modify-content`](Etape-11-modify-content) | Passe le code de l'article en français (commentaires, noms) | ✅ |
| 12 | [`/optimize-content`](Etape-12-optimize-content) | Améliore la lecture : titres, paragraphes, enchaînements | ✅ |
| 13 | [`/publish-content`](Etape-13-publish-content) | Envoie l'article en brouillon WordPress avec ses images |  |

### ③ Maillage interne

| # | Commande | Ce qu'elle fait | Appels `claude -p` |
|:-:|---|---|:-:|
| 14 | [`/maillage`](Etape-14-maillage) | Propose les liens internes entre articles, avec preuve | ✅ |
| 15 | [`/publish-maillage`](Etape-15-publish-maillage) | Pose ces liens dans les articles en ligne |  |

<sub>Toutes les commandes sont lancées par Claude dans la session et contiennent des étapes déterministes. ✅ = certaines étapes font en plus des appels `claude -p` en mode headless.</sub>

## 🚦 Par où commencer ?

1. 🛠️ [Installer le projet](Installation) (Windows uniquement)
2. ▶️ [Le lancer dans Claude Desktop](Demarrage-dans-Claude-Desktop)
3. 📚 Déposer un pdf dans `corpusdedepart/` puis taper `/ragpipeline`
4. ✍️ Écrire un premier article avec `/create-content <ta question>`

Pour aller plus loin : 📂 [Organisation des données](Organisation-des-donnees) · 🧰 [Outils d'analyse](Outils-d-analyse)

## 🔁 Le cycle de vie d'un article

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Créé: /create-content
    Créé --> Modifié: /modify-content
    Modifié --> Optimisé: /optimize-content
    Optimisé --> Brouillon: /publish-content
    Brouillon --> En_ligne: mise en ligne manuelle
    En_ligne --> Maillé: /maillage + /publish-maillage
    note right of Brouillon: Une nouvelle modification ou optimisation<br/>repasse l'article en « non publié »
```
