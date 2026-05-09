---
name: analyser-probleme-ml
description: >
  Utilise ce skill quand l'utilisateur dit :
  "quel modèle utiliser pour", "comment résoudre ce problème ML", "analyse ce dataset",
  "choisis un algorithme", "je dois prédire", "comment entraîner un modèle",
  "évalue ce modèle", "quelles features utiliser", "explique-moi comment fonctionne [algorithme]",
  "prépare-moi sur le Machine Learning".
  NE PAS utiliser pour : du deep learning pur (CNN, LLM, transformers),
  de la visualisation de données sans modélisation, ou des questions purement statistiques sans ML.
---

# Vue d'ensemble

Ce skill analyse un problème de données ou une question ML, recommande le modèle le plus adapté, explique le raisonnement étape par étape, identifie les features pertinentes et les pièges à éviter, puis fournit un plan d'implémentation concret.

## Processus

1. **Identifier le type de problème** : classification binaire, multiclasse, régression, clustering, réduction de dimension, détection d'anomalies, ou série temporelle. Si le type n'est pas explicite, le déduire du contexte et le préciser.

2. **Analyser les données disponibles** : identifier le volume estimé, la nature des variables (numériques, catégorielles, textuelles, temporelles), la présence de valeurs manquantes mentionnées, et le ratio cible/features si pertinent.

3. **Recommander le(s) modèle(s) adapté(s)** : proposer un modèle principal avec justification précise, et un modèle alternatif si pertinent. Choisir selon : interprétabilité requise, volume de données, présence de relations non-linéaires, temps d'entraînement disponible.

4. **Détailler le pipeline complet** :
   - Prétraitement : encodage, normalisation/standardisation, gestion des valeurs manquantes
   - Feature engineering : transformations utiles, création de variables dérivées
   - Séparation train/validation/test avec les proportions recommandées
   - Entraînement et tuning des hyperparamètres clés
   - Évaluation avec les métriques adaptées au problème

5. **Identifier les pièges classiques** : overfitting, data leakage, classes déséquilibrées, multicolinéarité, biais d'évaluation. Préciser comment les détecter et les corriger.

6. **Fournir les métriques d'évaluation** : préciser pourquoi chaque métrique est choisie (ex : F1-score si classes déséquilibrées, RMSE si les grandes erreurs doivent être pénalisées davantage).

7. **Proposer un snippet de code Python minimal** si demandé, avec scikit-learn comme bibliothèque par défaut.

## Format de sortie

**Problème identifié :** [type + justification en une phrase]

**Modèle recommandé :** [nom] — [justification en 2-3 phrases]
**Alternative :** [nom] — [quand préférer cette alternative]

**Pipeline :**
- Prétraitement : [étapes spécifiques]
- Features : [recommandations]
- Split : [proportions]
- Hyperparamètres clés : [liste avec valeurs de départ]

**Métriques d'évaluation :** [liste avec justification]

**Pièges à surveiller :** [liste numérotée]

**Code minimal :** [snippet si demandé]

## Règles

- Ne jamais recommander un modèle complexe si un modèle simple fait le travail (régression logistique avant XGBoost)
- Toujours justifier chaque recommandation avec un argument technique précis, pas une généralité
- Si les données sont insuffisantes pour faire une recommandation solide, demander les informations manquantes avant de répondre
- Toujours mentionner au moins un piège spécifique au type de problème
- Les métriques doivent être adaptées au problème, jamais juste "accuracy" par défaut

## Cas limites

- Si l'utilisateur ne précise pas la taille du dataset : supposer un volume moyen (< 100k lignes) et le préciser
- Si plusieurs types de problèmes sont possibles : les lister et demander de confirmer avant de continuer
- Si le domaine métier est mentionné (santé, finance, RH) : adapter les recommandations aux contraintes réglementaires ou éthiques spécifiques
- Si les données sont textuelles : orienter vers TF-IDF + classifieur classique avant de mentionner des approches deep learning

## Checklist qualité

- [ ] Le type de problème est explicitement identifié
- [ ] La recommandation de modèle est justifiée techniquement
- [ ] Le pipeline couvre prétraitement, entraînement et évaluation
- [ ] Au moins un piège spécifique est mentionné
- [ ] Les métriques sont adaptées (pas juste accuracy)
- [ ] Le format de sortie est respecté
