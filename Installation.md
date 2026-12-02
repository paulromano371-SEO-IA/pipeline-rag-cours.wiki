# 🛠️ Installation

> ⚠️ **Windows uniquement.** Le projet n'a été développé et testé que sous Windows : `requirements.txt` contient des paquets Windows-only (`win32_setctime`, `pyreadline3`) et les dépendances système s'installent via `winget`. Aucune compatibilité macOS/Linux n'est garantie.

```mermaid
flowchart LR
    S0["0 · Cloner le dépôt"] --> S1["1 · Visual C++ Build Tools"]
    S1 --> S2["2 · Tesseract OCR"]
    S2 --> S3["3 · Environnement Python"]
    S3 --> OK(["✅ Prêt"])
```

## Étape 0 — Récupérer le projet

Toutes les commandes suivantes s'exécutent depuis la racine du dépôt (le dossier qui contient `.claude/` et `requirements.txt`).

```bash
git clone https://github.com/paulromano371-SEO-IA/pipeline-rag-cours
cd pipeline-rag-cours
```

## Étape 1 — Visual C++ Build Tools *(obligatoire avant l'étape 3)*

`stringzilla` (dépendance de `pix2tex`) n'a pas de wheel précompilé pour Windows : `pip` compile ses sources, ce qui échoue sans compilateur C++. Il faut le standard **C++17** (Visual Studio 2019+ ou Build Tools 2022).

```bash
winget install --id Microsoft.VisualStudio.2022.BuildTools --override "--quiet --wait --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"
```

> 💡 Variante graphique : `winget install --id Microsoft.VisualStudio.2022.BuildTools` sans `--override`, puis cocher **« Desktop development with C++ »**.

## Étape 2 — Tesseract OCR *(recommandé avant l'étape 3)*

```bash
winget install --id UB-Mannheim.TesseractOCR
```

- Installé dans `C:\Program Files\Tesseract-OCR\tesseract.exe`, l'emplacement attendu par le code : **rien à ajouter au PATH**.
- Les langues français/anglais sont déjà fournies dans `.claude/skills/rag-nottext/scripts/tessdata/`.
- Indispensable pour [`/rag-nottext`](Etape-03-rag-nottext).

## Étape 3 — Environnement Python

```bash
python -m venv .venv-rag
.venv-rag/Scripts/python.exe -m pip install -r requirements.txt
```

---

➡️ Suite : [▶️ Démarrage dans Claude Desktop](Demarrage-dans-Claude-Desktop)
