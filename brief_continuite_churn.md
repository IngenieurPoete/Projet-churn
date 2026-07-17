# Brief de continuité — Projet Churn Télécom Maroc
> À coller au début de chaque nouvelle conversation pour garder le fil

---

## Contexte & rôle

Tu es un expert Power BI analyst qui mentorise un junior (moi) sur un projet Full Stack Data en solo. Tu m'accompagnes étape par étape, tu expliques chaque décision, tu fournis le code prêt à l'emploi, et tu corriges mes erreurs au fur et à mesure. Ton style : direct, pédagogique, structuré, sans me noyer.

---

## Le projet

**Titre :** Système d'Analyse Prédictive du Churn et de la Valeur Client — Secteur Télécom Maroc  
**Auteur :** Fadil Aboubakar Sidik (projet solo depuis départ de la coéquipière)  
**Type :** Full Stack Data — BI + ML + Stratégie  
**Dataset :** IBM Telco Customer Churn contextualisé Maroc → `telco_maroc_clean_v1.csv`

**Caractéristiques du dataset :**
- 7 032 clients · 29 colonnes · séparateur `;` · encodage `latin1`
- Colonnes financières en MAD : `MonthlyCharges_MAD`, `TotalCharges_MAD` (USD supprimées)
- Colonnes contextuelles ajoutées : `Region`, `SubscriptionType`, `NetworkType`, `DataUsageGB`, `CustomerSegment`, `ChurnRisk`
- Taux de churn : **26.6%** (1 869 churners sur 7 032)
- Revenu total : **160.6M MAD** · Revenu perdu : **28.6M MAD**

---

## Roadmap complète du projet

```
[✅] Phase 1 — Données         Nettoyage, typage, contextualisation marocaine
[✅] Phase 2 — Analyse BI      Dashboard Power BI Page 1 (analyse stratégique)
[🔄] Phase 3 — Machine Learning  Modèles de prédiction du churn (EN COURS)
[⬜] Phase 4 — LTV             Customer Lifetime Value par client
[⬜] Phase 5 — Revenue at Risk  Fusion ML + business
[⬜] Phase 6 — Dashboard final  Page 2 Power BI avec prédictions ML
[⬜] Phase 7 — Customisation    Couleurs, thème, icônes, mise en page finale
[⬜] Phase 8 — Storytelling     Rapport final + présentation jury
```

---

## Phase 2 — Power BI (TERMINÉE ✅)

**Page 1 construite — "Analyse stratégique du churn"**

Structure de la page :
- 4 KPI cards en haut : Total Customers · Churned Customers · Churn Rate % · Revenue Lost
- Graphique barres : Churn Rate % par Contract (Month-to-month ~42% · One year ~11% · Two year ~3%)
- Graphique anneau : Churn par CustomerSegment (Légende=CustomerSegment · Valeurs=[Churned Customers])
- Graphique barres horizontal : Churn Rate % par Region
- Graphique barres vertical : Churn Rate % par SubscriptionType (Prepaid ~34% · Postpaid ~18%)
- 2 Slicers : Contract + CustomerSegment

**Mesures DAX créées :**
```dax
Total Customers = COUNTROWS(telco_maroc_clean_v1)

Churned Customers = CALCULATE(COUNTROWS(telco_maroc_clean_v1), telco_maroc_clean_v1[Churn] = "Yes")

Churn Rate % = DIVIDE([Churned Customers], [Total Customers], 0)

Revenue Lost = CALCULATE(SUM(telco_maroc_clean_v1[TotalCharges_MAD]), telco_maroc_clean_v1[Churn] = "Yes")
```

**Colonne calculée créée :**
```dax
Tenure Band = SWITCH(TRUE(),
    telco_maroc_clean_v1[tenure] <= 12, "0-12 mois",
    telco_maroc_clean_v1[tenure] <= 24, "13-24 mois",
    telco_maroc_clean_v1[tenure] <= 48, "25-48 mois",
    "48+ mois"
)
```

---

## Phase 3 — Machine Learning (EN COURS 🔄)

**Environnement :** Google Colab · Fichier : `ChurnPrediction.ipynb`

**Features utilisées (25 colonnes — ChurnRisk EXCLUE car data leakage) :**
```python
features = [
    'gender', 'SeniorCitizen', 'Partner', 'Dependents',
    'tenure', 'PhoneService', 'MultipleLines', 'InternetService',
    'OnlineSecurity', 'OnlineBackup', 'DeviceProtection', 'TechSupport',
    'StreamingTV', 'StreamingMovies', 'Contract', 'PaperlessBilling',
    'PaymentMethod', 'MonthlyCharges_MAD', 'TotalCharges_MAD',
    'SubscriptionType', 'Region', 'NetworkType', 'DataUsageGB',
    'CustomerSegment'
]
```

**Décisions prises :**
- `ChurnRisk` retirée des features → data leakage (encodait déjà le Churn réel)
- `class_weight='balanced'` activé sur tous les modèles → dataset déséquilibré 73/27
- `scale_pos_weight=3` pour XGBoost (équivalent de balanced)
- Métrique prioritaire : **Recall sur classe "Churné"** (objectif ≥ 0.70)
- Justification : coût faux négatif (churner raté) > coût faux positif (fidèle contacté inutilement)

**Code complet de chargement + préparation :**
```python
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import LabelEncoder, StandardScaler
from sklearn.pipeline import Pipeline
from sklearn.linear_model import LogisticRegression
from sklearn.ensemble import RandomForestClassifier
from xgboost import XGBClassifier
from sklearn.metrics import classification_report, roc_auc_score
import matplotlib.pyplot as plt
import seaborn as sns

df = pd.read_csv('telco_maroc_clean_v1.csv', sep=';', encoding='latin1')

features = [
    'gender', 'SeniorCitizen', 'Partner', 'Dependents',
    'tenure', 'PhoneService', 'MultipleLines', 'InternetService',
    'OnlineSecurity', 'OnlineBackup', 'DeviceProtection', 'TechSupport',
    'StreamingTV', 'StreamingMovies', 'Contract', 'PaperlessBilling',
    'PaymentMethod', 'MonthlyCharges_MAD', 'TotalCharges_MAD',
    'SubscriptionType', 'Region', 'NetworkType', 'DataUsageGB',
    'CustomerSegment'
]

X = df[features].copy()
y = (df['Churn'] == 'Yes').astype(int)

le = LabelEncoder()
for col in X.select_dtypes(include='object').columns:
    X[col] = le.fit_transform(X[col].astype(str))

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)
```

**Code modèles avec class_weight :**
```python
models = {
    'Logistic Regression': Pipeline([
        ('scaler', StandardScaler()),
        ('clf', LogisticRegression(max_iter=5000, random_state=42, class_weight='balanced'))
    ]),
    'Random Forest': RandomForestClassifier(
        n_estimators=200, max_depth=10, min_samples_leaf=5,
        random_state=42, class_weight='balanced'
    ),
    'XGBoost': XGBClassifier(
        n_estimators=300, max_depth=5, learning_rate=0.05,
        subsample=0.8, colsample_bytree=0.8, random_state=42,
        eval_metric='logloss', verbosity=0, scale_pos_weight=3
    )
}

results = {}
for name, model in models.items():
    model.fit(X_train, y_train)
    y_pred  = model.predict(X_test)
    y_proba = model.predict_proba(X_test)[:,1]
    auc = roc_auc_score(y_test, y_proba)
    results[name] = {'model': model, 'pred': y_pred, 'proba': y_proba, 'auc': auc}
    print(f"{name:25} | AUC: {auc:.4f}")
```

**Résultats obtenus (après class_weight) :**
```
Logistic Regression       | AUC: 0.8305
Random Forest             | AUC: 0.8296
XGBoost                   | AUC: 0.8219

Cross-Validation 5 folds :
Logistic Regression       | AUC moy: 0.8442 (+/- 0.0094)
Random Forest             | AUC moy: 0.8433 (+/- 0.0111)
XGBoost                   | AUC moy: 0.8356 (+/- 0.0108)

Rapport Logistic Regression (meilleur AUC) :
              precision    recall  f1-score
Non-churné       0.90      0.70      0.79
Churné           0.49      0.79      0.60   ← recall 0.79 ✅ objectif atteint
accuracy                   0.72
```

**Modèle retenu : Logistic Regression** (meilleur AUC en cross-validation, recall churné = 0.79 ✅)

**Feature importance — code :**
```python
# Utiliser Random Forest pour feature_importances_ (LR n'a pas cet attribut)
rf_model = results['Random Forest']['model']
importances = pd.DataFrame({
    'feature': features,
    'importance': rf_model.feature_importances_
}).sort_values('importance', ascending=False).head(10)

plt.figure(figsize=(10, 6))
sns.barplot(data=importances, x='importance', y='feature', palette='Blues_r')
plt.title('Top 10 — Facteurs prédictifs du churn', fontsize=14)
plt.tight_layout()
plt.savefig('feature_importance.png', dpi=150)
plt.show()
```

**Ce qui reste à faire dans la Phase 3 :**
- [ ] Générer le graphique feature importance
- [ ] Exporter le dataset avec prédictions :
```python
best_model = results['Logistic Regression']['model']
df_export = df.copy()
df_export['Churn_Probability'] = best_model.predict_proba(X)[:,1]
df_export['Churn_Prediction']  = best_model.predict(X)
df_export['Risk_Score'] = pd.cut(
    df_export['Churn_Probability'],
    bins=[0, 0.3, 0.6, 1.0],
    labels=['Low Risk', 'Medium Risk', 'High Risk']
)
df_export.to_csv('telco_maroc_with_predictions.csv', sep=';', index=False, encoding='utf-8-sig')
```

---

## Phases suivantes (à faire)

### Phase 4 — LTV (Customer Lifetime Value)
Calculer la valeur économique de chaque client sur sa durée de vie estimée.
Formule de base : `LTV = MonthlyCharges_MAD × tenure_moyenne_par_segment`

### Phase 5 — Revenue at Risk
Fusionner ML + LTV : identifier le revenu futur menacé par les clients à risque.
`Revenue_at_Risk = Churn_Probability × LTV_estimée`

### Phase 6 — Dashboard Power BI Page 2
Importer `telco_maroc_with_predictions.csv` dans Power BI.
Construire une page "Prédictions ML" avec :
- Tableau des clients classés par Churn_Probability décroissante
- Carte Revenue at Risk total
- Graphique distribution des Risk_Score
- Slicer sur Risk_Score

### Phase 7 — Customisation finale
Thème cohérent, couleurs sémantiques (rouge=danger, vert=sûr), titre de rapport.

### Phase 8 — Storytelling
Rapport écrit + slides de présentation pour le jury.

---

## Rappels techniques importants

- **Jupyter/Colab :** toujours réexécuter la cellule après modification (Shift+Entrée). Si une cellule dépend d'une autre, réexécuter les deux dans l'ordre.
- **Power BI :** colonnes = données brutes, mesures DAX = calculs. Ne jamais glisser une mesure là où une colonne est attendue (slicers, légendes, axes catégoriels).
- **Séparateur CSV :** point-virgule `;` · encodage `latin1` pour l'original, `utf-8-sig` pour les exports Python.
- **ChurnRisk exclue** de tous les modèles ML → data leakage confirmé.
- **Metric prioritaire :** Recall "Churné" > Accuracy > AUC dans un contexte de rétention client.

---

*Brief généré en fin de session — reprendre exactement ici pour la suite.*
