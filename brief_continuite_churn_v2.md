# Brief de continuité v2 — Projet Churn Télécom Maroc
> À coller au début de chaque nouvelle conversation pour garder le fil

---

## Contexte & rôle

Tu es un expert Power BI analyst qui mentorise un junior (moi) sur un projet Full Stack Data en solo. Tu m'accompagnes étape par étape, tu expliques chaque décision, tu fournis le code prêt à l'emploi, et tu corriges mes erreurs au fur et à mesure. Ton style : direct, pédagogique, structuré, sans me noyer. Tu me guides geste par geste dans Power BI car mon niveau est intermédiaire — je progresse vite mais j'ai besoin d'instructions précises (où cliquer, quel menu, quel paramètre).

---

## Le projet

**Titre :** Système d'Analyse Prédictive du Churn et de la Valeur Client — Secteur Télécom Maroc
**Auteur :** Fadil Aboubakar Sidik (projet solo)
**Type :** Full Stack Data — BI + ML + Stratégie
**Fichiers clés :**
- `telco_maroc_clean_v1.csv` → dataset original (sep=`;` · encoding=`latin1`)
- `telco_maroc_final.csv` → dataset enrichi avec prédictions ML + LTV + Revenue at Risk (sep=`;` · encoding=`utf-8-sig`)
- `ChurnPrediction.ipynb` → notebook Google Colab avec tout le code ML

**Caractéristiques du dataset :**
- 7 032 clients · séparateur `;` · encodage `latin1`
- Colonnes financières en MAD uniquement : `MonthlyCharges_MAD`, `TotalCharges_MAD` (colonnes USD supprimées)
- Taux de churn : **26.6%** (1 869 churners)
- Revenu total : **160.6M MAD** · Revenu perdu : **28.6M MAD**

---

## Roadmap complète — État actuel

```
[✅] Phase 1 — Données         Nettoyage, typage, contextualisation marocaine
[✅] Phase 2 — Analyse BI      Dashboard Power BI Page 1 (analyse stratégique)
[✅] Phase 3 — Machine Learning  Modèles entraînés, évalués, exportés
[✅] Phase 4 — LTV             Customer Lifetime Value calculée par client
[✅] Phase 5 — Revenue at Risk  Fusion ML + LTV complète
[🔄] Phase 6 — Dashboard Page 2  Structure faite, customisation EN COURS
[⬜] Phase 7 — Customisation    Page 1 à harmoniser + finitions Page 2
[⬜] Phase 8 — Storytelling     Rapport final + présentation jury
```

---

## Phase 3 — Machine Learning (TERMINÉE ✅)

**Modèle retenu : Logistic Regression**
- AUC cross-validation : **0.8442** (meilleur des 3)
- Recall "Churné" : **0.79** ✅ (objectif ≥ 0.70 atteint)
- `class_weight='balanced'` activé — dataset déséquilibré 73/27
- `ChurnRisk` exclue des features → data leakage confirmé

**Résultats des 3 modèles :**
```
Logistic Regression  | AUC moy: 0.8442 (+/- 0.0094)  ← retenu
Random Forest        | AUC moy: 0.8433 (+/- 0.0111)
XGBoost              | AUC moy: 0.8356 (+/- 0.0108)

Rapport Logistic Regression :
              precision  recall  f1-score
Non-churné       0.90    0.70      0.79
Churné           0.49    0.79      0.60  ← recall 0.79 ✅
accuracy                 0.72
```

**Justification métrique documentée pour le rapport :**
"Nous avons optimisé le Recall plutôt que l'Accuracy car le coût d'un faux négatif (churner non détecté = revenu perdu définitivement) est supérieur au coût d'un faux positif (client fidèle contacté inutilement = coût marketing marginal)."

---

## Phase 4+5 — LTV + Revenue at Risk (TERMINÉES ✅)

**Formules appliquées :**
```python
# LTV = MonthlyCharges_MAD × tenure_moyen_du_segment
df_export['Tenure_Moyen_Segment'] = df_export['CustomerSegment'].map(
    df_export.groupby('CustomerSegment')['tenure'].mean()
)
df_export['LTV'] = df_export['MonthlyCharges_MAD'] * df_export['Tenure_Moyen_Segment']
df_export['Revenue_at_Risk'] = df_export['Churn_Probability'] * df_export['LTV']
```

**Résultats clés :**
```
Tenure moyen par segment :
  High Value    → 40.8 mois
  Low Value     → 28.8 mois
  Medium Value  → 26.2 mois

LTV moyenne globale     : 22 427 MAD
LTV par segment :
  High Value    → 38 969 MAD
  Medium Value  → 16 486 MAD
  Low Value     →  6 583 MAD

=== Revenue at Risk ===
LTV totale portefeuille  : 157 704 833 MAD
Revenue at Risk total    :  74 762 444 MAD  ← chiffre choc du projet
Part du portefeuille     :          47.4%

Par segment :
  High Value    → 52 581 339 MAD (50.6%) ← priorité critique
  Medium Value  → 19 343 048 MAD (46.3%)
  Low Value     →  2 838 057 MAD (23.5%)

Par Risk Score :
  High Risk     → 50 433 312 MAD
  Medium Risk   → 17 068 003 MAD
  Low Risk      →  7 261 128 MAD
```

**Nouvelles colonnes dans telco_maroc_final.csv :**
- `Churn_Probability` → probabilité individuelle de churn (0 à 1)
- `Churn_Prediction` → 0 ou 1
- `Risk_Score` → Low Risk / Medium Risk / High Risk
- `LTV` → valeur client estimée en MAD
- `Revenue_at_Risk` → revenu futur menacé en MAD
- `Tenure_Moyen_Segment` → tenure moyen du segment du client

---

## Phase 6 — Dashboard Power BI (EN COURS 🔄)

### Page 1 — "Analyse Stratégique du Churn" (structure faite, couleurs à harmoniser)

**Structure construite :**
- 4 KPI cards : Total Customers (7032) · Churned Customers (1869) · Churn Rate % (26.58%) · Revenue Lost (28.63M MAD)
- Graphique barres : Churn Rate % par Contract → Month-to-month 42.71% · One year 11.28% · Two year 2.85%
- Graphique anneau : Churn par CustomerSegment (Légende=CustomerSegment · Valeurs=[Churned Customers])
- Graphique barres horizontal : Churn Rate % par Region
- Graphique barres vertical : Churn Rate % par SubscriptionType
- 2 Slicers : Contract + CustomerSegment
- Titre : "Analyse Strategique du Churn - Maroc Telecom"

**Mesures DAX (table : telco_maroc_clean_v1) :**
```dax
Total Customers = COUNTROWS(telco_maroc_clean_v1)
Churned Customers = CALCULATE(COUNTROWS(telco_maroc_clean_v1), telco_maroc_clean_v1[Churn] = "Yes")
Churn Rate % = DIVIDE([Churned Customers], [Total Customers], 0)
Revenue Lost = CALCULATE(SUM(telco_maroc_clean_v1[TotalCharges_MAD]), telco_maroc_clean_v1[Churn] = "Yes")
```

**Ce qui reste sur Page 1 :**
- [ ] Harmoniser les couleurs avec Page 2 (même code couleur rouge/orange/vert)
- [ ] Colorier barres Contract : Month-to-month=rouge · One year=orange · Two year=vert
- [ ] Colorier anneau segment : High Value=rouge · Medium Value=orange · Low Value=vert
- [ ] Accents colorés sur KPI cards (bordure supérieure colorée)

### Page 2 — "Prédictions ML & Revenue at Risk" (EN COURS)

**Structure construite :**
- 3 KPI cards : LTV Totale (157.70M MAD) · Revenue at Risk (74.76M MAD) · Part menacée (47.41%)
- Graphique barres horizontal : Revenue at Risk par CustomerSegment → High=rouge · Medium=jaune/orange · Low=vert ✅
- Graphique anneau : Distribution Risk Score (couleurs appliquées) ✅
- Slicer Risk_Score (à convertir en tuiles colorées)
- Tableau : customerID · CustomerSegment · Contract · Region · Churn_Probability · Risk_Score · LTV · Revenue at Risk

**Problèmes connus sur Page 2 à corriger :**
- [ ] Tableau trié par Revenue_at_Risk DÉCROISSANT (actuellement croissant)
- [ ] Supprimer la ligne "Total" en bas du tableau : Format → Options du visuel → Totaux → désactiver
- [ ] Slicer Risk_Score : passer en style Tuile + colorier High=rouge · Medium=orange · Low=vert
- [ ] Churn_Probability formatée en % (actuellement décimal 0.01)
- [ ] Ajouter zones de texte légende sous graphique barres : ● Priorité critique (rouge) · ● Priorité moyenne (orange) · ● Faible impact (vert)
- [ ] Ajouter 4e KPI card : Clients High Risk = 1 908

**Mesures DAX (table : telco_maroc_final) :**
```dax
LTV Totale = SUM(telco_maroc_final[LTV])
Revenue at Risk = SUM(telco_maroc_final[Revenue_at_Risk])
Pct Portefeuille at Risk = DIVIDE([Revenue at Risk], [LTV Totale], 0)
```

---

## Code couleur sémantique — À appliquer partout de façon cohérente

| Signification | Couleur | Code Hex |
|---|---|---|
| Danger / High Risk / Critique | Rouge | `#E24B4A` |
| Attention / Medium Risk | Orange/Ambre | `#BA7517` |
| Sûr / Low Risk / Positif | Vert | `#1D9E75` |
| Neutre / Information | Bleu | `#378ADD` |

**Règle d'or :** ces 4 couleurs doivent être identiques sur les 2 pages. Un jury qui passe de Page 1 à Page 2 doit retrouver les mêmes codes couleur instinctivement.

---

## Checklist finale avant Phase 8 Storytelling

```
Page 1 :
[ ] Couleurs barres Contract (rouge/orange/vert)
[ ] Couleurs anneau CustomerSegment (rouge/orange/vert)
[ ] Accents KPI cards (bordures colorées)
[ ] Titre de page visible et propre

Page 2 :
[ ] Tableau trié Revenue_at_Risk décroissant
[ ] Total du tableau supprimé
[ ] Slicer en tuiles colorées
[ ] Churn_Probability en format %
[ ] Zones de texte légende ajoutées
[ ] 4e KPI card "Clients High Risk"

Global :
[ ] Même thème sur les 2 pages
[ ] Marges propres, pas de chevauchement
[ ] Titre global du rapport
```

---

## Rappels techniques importants

- **Power BI — Ne pas résumer :** pour Churn_Probability, LTV, Revenue_at_Risk dans le tableau → volet Valeurs → flèche → "Ne pas résumer"
- **Power BI — Mise en forme conditionnelle :** pour colorier Risk_Score dans le tableau → sélectionne tableau → Format → Mise en forme conditionnelle → Couleur d'arrière-plan → par règles
- **Power BI — Zones de texte :** Insertion → Zone de texte → caractère ● + texte + couleur de police
- **Power BI — Supprimer total tableau :** Format → Options du visuel → Totaux → désactiver "Total des lignes"
- **Jupyter/Colab :** toujours réexécuter toutes les cellules après réouverture (Kernel → Restart & Run All)
- **Séparateur CSV :** point-virgule `;` · original=`latin1` · exports Python=`utf-8-sig`

---

## Phase 8 — Storytelling (à faire après customisation)

Structure du rapport final à préparer :
1. Contexte et problématique (1 page)
2. Méthodologie (données + ML) (1 page)
3. Insights BI — Page 1 dashboard (2 pages)
4. Résultats ML — modèle + métriques + feature importance (2 pages)
5. Revenue at Risk — Page 2 dashboard (2 pages)
6. Recommandations stratégiques (1 page)
7. Conclusion (1 page)

---

*Brief v2 — mis à jour en fin de session. Reprendre exactement ici pour la suite.*
