# 🎬 Démo

https://github.com/user-attachments/assets/7f3fa9c2-2852-4a48-a07d-a81a00ea088b

## 💰 Tout le pipeline tourne sur un abonnement Claude Pro, sans API

Rag4Wordpress n'utilise jamais l'API payante d'Anthropic. Chaque agent appelle Claude Code en mode `claude -p` (sans interface), ce qui consomme l'abonnement **Claude Pro** au lieu d'une facture au token.

![Tableau de bord des coûts](images/tableau-de-bord-couts.png)

### Les chiffres réels du projet (13/10/2026 → 03/12/2026)

| | |
|---|---:|
| Appels à Claude                                     | **497 547** en 52 jours               |
| Coût si tout était passé par l'API (Haiku 5.5, TTC) | **1 166,74 €**                        |
| Abonnement Claude Pro                               | 21,60 € / mois                        |
| Coût réel de l'abonnement sur 52 jours (prorata)    | **36,90 €**                           |
| **Économie sur la période**                         | **1 129,84 €**, soit environ **97 %** |

> Prorata : 21,60 € ÷ 30,44 jours (mois moyen) × 52 jours = 36,90 €

### Pourquoi ça coûte si peu

- **Un forfait au lieu d'un compteur** : l'abonnement est fixe, quel que soit le nombre d'appels.
- **Le cache est utilisé au maximum** : 4,2 milliards de tokens ont été relus depuis le cache soit environ 2/3 des tokens totaux. Chaque appel commence par la même partie fixe, que Claude n'a pas besoin de retraiter.
- **Des appels courts et ciblés** : il n'y a que 1 million de tokens d'entrée non mis en cache, pour près d'un demi-million d'appels.
- Une **ingénierie avancée** des taches déterministes jamais soumises à Claude.
- Un **Harnais sur mesure** inclus dans le projet qui évite toute dérive de jugement de Claude.
- **Utilisation du modèle Haiku 5.5** le moins cher de Claude qui est très efficace lorsque les agents sont rigoureusement développés.


### Ce que coûterait chaque agent avec l'API

| Agent | Coût équivalent API | Appels |
|---|---:|---:|
| `/cours-condense` | 446,86 € | 1 055 |
| `/rag-graphe` | 363,82 € | 452 051 |
| `/optimize-content` | 151,97 € | 16 999 |
| `/maillage` | 75,33 € | 16 361 |
| `/create-content` | 39,71 € | 1 393 |
| `/rag-concepts` | 30,58 € | 4 099 |
| `/expressions-article` | 27,78 € | 2 289 |
| `/modify-content` | 16,63 € | 1 441 |
| `/rag-nottext` | 14,06 € | 1 859 |

> 💡 **À retenir** : sur une API facturée au token, le même travail aurait coûté **1 166,74 €** en 52 jours. Avec un abonnement Claude Pro, il a coûté **36,90 €**.
