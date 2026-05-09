# 🤖 ml-fondamentaux — Plugin Claude Cowork

Plugin Claude Cowork pour maîtriser le Machine Learning : analyse de problèmes, sélection de modèles, préparation aux examens.

Conçu pour les cours **Introduction au Machine Learning** et **Advanced Machine Learning**, utilisable par n'importe quel étudiant ou praticien data.

---

## Ce que fait ce plugin

- Analyse un problème de données et recommande le modèle adapté avec justification
- Détaille le pipeline complet : prétraitement, entraînement, évaluation
- Identifie les pièges classiques spécifiques au problème
- Génère des sessions de préparation à l'examen avec correction
- Fournit des snippets de code Python (scikit-learn) sur demande

---

## Structure

```
ml-fondamentaux/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   └── analyser-probleme/
│       └── SKILL.md
├── commands/
│   ├── analyser.md        ← /ml:analyser
│   └── exam.md            ← /ml:exam
├── references/
│   └── algorithmes.md
├── global-instructions.md
└── folder-instructions.md
```

---

## Installation

1. Télécharge ou clone ce dossier
2. Dans Claude Cowork, ouvre le dossier `ml-fondamentaux`
3. Cowork détecte automatiquement le plugin via `plugin.json`

---

## Commandes disponibles

| Commande | Description |
|---|---|
| `/ml:analyser` | Analyse un problème ML et recommande un modèle |
| `/ml:exam` | Lance une session de préparation à l'examen |

---

## Exemples d'utilisation

**Analyse de problème :**
```
/ml:analyser
J'ai un dataset de 50 000 clients avec leur historique d'achat, leur âge, leur localisation
et je veux prédire s'ils vont churner dans les 30 prochains jours.
```

**Préparation examen :**
```
/ml:exam
Thème : la validation croisée et l'overfitting
```

**Sans commande (déclenchement automatique) :**
```
Quel modèle utiliser pour classifier des emails en spam/non-spam avec 10 000 exemples ?
```

---

## Prérequis

- Claude Cowork installé (application desktop Claude)
- Aucune configuration supplémentaire requise

---

## Concepts couverts

Régression linéaire et logistique, SVM, arbres de décision, Random Forest, XGBoost/LightGBM, K-Means, DBSCAN, Isolation Forest, séries temporelles, feature engineering, validation croisée, métriques d'évaluation, gestion du déséquilibre de classes, détection d'overfitting.

---

## Contribution

Les améliorations sont les bienvenues : ouvrir une issue ou une pull request avec la modification du `SKILL.md` concerné.
