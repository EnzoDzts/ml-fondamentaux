# Référence : Algorithmes ML et cas d'usage

## Tableau de sélection rapide

| Problème | Volume faible (<10k) | Volume moyen (10k-1M) | Volume élevé (>1M) |
|---|---|---|---|
| Classification binaire | Régression logistique, SVM | Random Forest, XGBoost | XGBoost, LightGBM |
| Classification multiclasse | Régression logistique (OvR), SVM | Random Forest, XGBoost | LightGBM |
| Régression | Régression linéaire, Ridge | Random Forest, XGBoost | LightGBM, SGD |
| Clustering | K-Means, DBSCAN | K-Means, HDBSCAN | Mini-batch K-Means |
| Anomalie | Isolation Forest, LOF | Isolation Forest | Isolation Forest |
| Série temporelle | ARIMA, Prophet | Prophet, XGBoost | LightGBM avec features temporelles |

## Métriques par type de problème

**Classification équilibrée :** Accuracy, F1-macro
**Classification déséquilibrée :** F1-weighted, AUC-ROC, Precision-Recall AUC
**Régression :** MAE (robuste aux outliers), RMSE (pénalise les grandes erreurs), R²
**Clustering :** Silhouette score, Davies-Bouldin index
**Ranking :** NDCG, MAP

## Hyperparamètres clés à tuner en priorité

**Random Forest :** n_estimators (100-500), max_depth (None ou 5-20), min_samples_leaf (1-10)
**XGBoost :** learning_rate (0.01-0.3), n_estimators (100-1000), max_depth (3-8), subsample (0.6-1.0)
**SVM :** C (0.1-100), kernel (rbf/linear), gamma (scale/auto)
**K-Means :** n_clusters (méthode du coude), n_init (10), max_iter (300)

## Pièges classiques par problème

**Toujours vérifier :**
- Data leakage : aucune info du futur dans les features d'entraînement
- Standardisation : faire fit() uniquement sur train, transform() sur train+test
- Classes déséquilibrées : class_weight='balanced' ou SMOTE avant de conclure que le modèle est mauvais
- Overfitting : courbe d'apprentissage train vs validation, cross-validation obligatoire

**Série temporelle :**
- Ne jamais faire un split aléatoire - toujours TimeSeriesSplit
- Attention aux features qui encodent implicitement le temps

**Clustering :**
- K-Means suppose des clusters sphériques et de taille similaire
- Normaliser avant K-Means, DBSCAN est sensible à epsilon
