# Documentation des mesures DAX

Projet **Power BI Finance Dashboard : P&L et Budget vs Actual**. 43 mesures, table `_Mesures`, organisées en dossiers d'affichage.

## Convention de signe (à lire en premier)

| Source | Revenus | Charges (COGS, OpEx) |
|---|---|---|
| `GL_Actuals[Amount]` | positifs (Credit) | **négatives** (Debit) |
| `Budget[Budget_Amount]` | positifs | **positives** |

- `Total Budget` re-signe le budget avec `Chart_of_Accounts[Sign]` ; `Total Actual` ne le fait pas, car le GL est déjà signé.
- Après cela, **Réel − Budget est positif quand il est favorable, sur toutes les lignes**, et les totaux sont le résultat net.
- Les mesures du P&L (`COGS …`, `OpEx …`) sont affichées en **positif** (`ABS`). Leurs écarts (`COGS variance`, `OpEx variance`) sont donc calculés **Budget − Réel**, pour garder « positif = favorable ».
- Les mesures de variance du P&L (`Revenue variance`, `Net Profit variance`…) sont en Réel − Budget.
- Test de cohérence : `Check Variance` (masquée) doit valoir 0 partout.

## 01 - Base

| Mesure | Formule | Format | Rôle |
|---|---|---|---|
| `Total Actual` | `SUM ( GL_Actuals[Amount] )` | `#,0` | Somme des montants du Grand Livre. Déjà signés dans le GL : revenus positifs, charges négatives. |
| `Total Budget` | `SUMX(Budget, Budget[Budget_Amount]*RELATED(Chart_of_Accounts[Sign]))` | `#,0` | Budget re-signé avec `Chart_of_Accounts[Sign]` (+1 revenus, −1 charges), car `Budget.csv` stocke tout en positif. Rend Réel et Budget comparables. |

## 02 - P&L actual (réel)

| Mesure | Formule | Format | Rôle |
|---|---|---|---|
| `Revenue actual` | `CALCULATE ( [Total Actual], Chart_of_Accounts[Category] = "Revenue" )` | `#,0` | Chiffre d'affaires réel (catégorie Revenue). |
| `COGS actual` | `ABS(CALCULATE([Total Actual],Chart_of_Accounts[Category]="COGS"))` | `#,0` | Coût des ventes réel, affiché en positif. |
| `OpEx actual` | `ABS(CALCULATE([Total Actual],Chart_of_Accounts[Category]="OpEx"))` | `#,0` | Charges opérationnelles réelles, affichées en positif. |
| `Gross Margin actual` | `[Revenue actual]-[COGS actual]` | `#,0` | Marge brute réelle = Revenue − COGS. |
| `Net Profit actual` | `[Revenue actual]-[COGS actual]-[OpEx actual]` | `#,0` | Résultat net réel = marge brute − OpEx. |
| `Gross Margin % actual` | `DIVIDE([Gross Margin actual],[Revenue actual])` | `0.0%;-0.0%;0.0%` | Taux de marge brute réel. Vide si pas de revenu (ex. département Admin). |
| `Net Profit % actual` | `DIVIDE([Net Profit actual],[Revenue actual])` | `0.0%;-0.0%;0.0%` | Taux de marge nette réel. |

## 03 - P&L budget

| Mesure | Formule | Format | Rôle |
|---|---|---|---|
| `COGS budget` | `ABS(CALCULATE([Total Budget],Chart_of_Accounts[Category]="COGS"))` | `#,0` | Coût des ventes budgété, en positif. |
| `Revenue budget` | `CALCULATE ( [Total Budget], Chart_of_Accounts[Category] = "Revenue" )` | `#,0` | Chiffre d'affaires budgété. |
| `OpEx budget` | `ABS(CALCULATE([Total Budget],Chart_of_Accounts[Category]="OpEx"))` | `#,0` | Charges opérationnelles budgétées, en positif. |
| `Gross Margin budget` | `[Revenue budget]-[COGS budget]` | `#,0` | Marge brute budgétée. |
| `Net Profit budget` | `[Revenue budget]-[COGS budget]-[OpEx budget]` | `#,0` | Résultat net budgété. |
| `Gross Margin % budget` | `DIVIDE([Gross Margin budget],[Revenue budget])` | `0.0%;-0.0%;0.0%` | Taux de marge brute budgété (divisé par le revenu **budgété**). |
| `Net Profit % budget` | `DIVIDE([Net Profit budget],[Revenue budget])` | `0.0%;-0.0%;0.0%` | Taux de marge nette budgété. |

## 04 - Variance

| Mesure | Formule | Format | Rôle |
|---|---|---|---|
| `Variance Value` | `[Total Actual] - [Total Budget]` | `+#,0;-#,0;0` | Écart Réel − Budget sur valeurs signées. Positif = favorable au résultat, pour toutes les lignes ; au total, égal à `Net Profit variance`. |
| `Variance %` | `DIVIDE([Variance Value],ABS([Total Budget]))` | `+0.0%;-0.0%;0.0%` | Écart relatif. `ABS()` au dénominateur : conserve le sens de l'écart quand le budget est négatif (charges). |
| `Revenue variance` | `[Revenue actual]-[Revenue budget]` | `+#,0;-#,0;0` | Réel − Budget. Positif = favorable. |
| `Gross Margin variance` | `[Gross Margin actual]-[Gross Margin budget]` | `+#,0;-#,0;0` | Réel − Budget. Positif = favorable. |
| `Net Profit variance` | `[Net Profit actual]-[Net Profit budget]` | `+#,0;-#,0;0` | Réel − Budget. Positif = favorable. |
| `COGS variance` | `[COGS budget]-[COGS actual]` | `+#,0;-#,0;0` | **Budget − Réel** (les charges sont en positif) : positif = économie = favorable. |
| `OpEx variance` | `[OpEx budget]-[OpEx actual]` | `+#,0;-#,0;0` | **Budget − Réel** : positif = économie = favorable. |
| `Gross Margin % variance` | `ROUND([Gross Margin % actual] - [Gross Margin % budget],3)` | `+0.0%;-0.0%;0.0%` | Écart de taux de marge brute, en points de %. Arrondi à 0,1 pt pour éviter un « −0,0 % » rouge sur un écart négligeable. |

## 05 - Time Intelligence

| Mesure | Formule | Format | Rôle |
|---|---|---|---|
| `Revenue YTD actual` | `TOTALYTD ( [Revenue actual], Dim_Date[Date] )` | `#,0` | Revenu réel cumulé depuis le 1er janvier (repart de zéro chaque année). |
| `Revenue YTD budget` | `TOTALYTD ( [Revenue budget], Dim_Date[Date] )` | `#,0` | Revenu budgété cumulé depuis le 1er janvier. |
| `Revenue YTD variance` | `[Revenue YTD actual]-[Revenue YTD budget]` | `+#,0;-#,0;0` | Écart cumulé du revenu. Positif = favorable. |
| `Revenue PM` | `IF ( HASONEVALUE ( Dim_Date[Year-Month] ), CALCULATE ( [Revenue actual], DATEADD ( Dim_Date[Date], -1, MONTH ) ) )` | `#,0` | Revenu du mois précédent. Vide hors contexte d'un seul mois (le total n'aurait pas de sens). |
| `Revenue MoM %` | `DIVIDE ( [Revenue actual] - [Revenue PM], [Revenue PM] )` | `+0.0%;-0.0%;0.0%` | Croissance mensuelle du revenu. Vide pour le premier mois du calendrier. |
| `Revenue PY` | `IF ( HASONEVALUE ( Dim_Date[Year] ), CALCULATE ( [Revenue actual], SAMEPERIODLASTYEAR ( Dim_Date[Date] ) ) )` | `#,0` | Revenu de la même période l'an dernier. Vide si plusieurs années sont sélectionnées. |
| `Revenue YoY %` | `DIVIDE ( [Revenue actual] - [Revenue PY], [Revenue PY] )` | `+0.0%;-0.0%;0.0%` | Croissance annuelle du revenu. Vide pour 2023 (pas de 2022). |
| `COGS YTD actual` | `TOTALYTD ( [COGS actual], Dim_Date[Date] )` | `#,0` | COGS réel cumulé. |
| `OpEx YTD actual` | `TOTALYTD ( [OpEx actual], Dim_Date[Date] )` | `#,0` | OpEx réel cumulé. |
| `Net Profit YTD actual` | `[Revenue YTD actual] - [COGS YTD actual] - [OpEx YTD actual]` | `#,0` | Résultat net réel cumulé = Revenue YTD − COGS YTD − OpEx YTD (équivalent à `TOTALYTD([Net Profit actual], …)`). |
| `COGS YTD budget` | `TOTALYTD ( [COGS budget], Dim_Date[Date] )` | `#,0` | COGS budgété cumulé. |
| `OpEx YTD budget` | `TOTALYTD ( [OpEx budget], Dim_Date[Date] )` | `#,0` | OpEx budgété cumulé. |
| `Net Profit YTD budget` | `[Revenue YTD budget] - [COGS YTD budget] - [OpEx YTD budget]` | `#,0` | Résultat net budgété cumulé. |

## 06 - Formatting

| Mesure | Formule | Format | Rôle |
|---|---|---|---|
| `Color Revenue variance` | `IF ( [Revenue variance] >= 0, "#2E7D32", "#C62828" )` | — | Vert `#2E7D32` si l'écart de revenu ≥ 0, rouge `#C62828` sinon. Pour la couleur de police (fx → Valeur du champ). |
| `Color Gross Margin variance` | `IF ( [Gross Margin % variance] >= 0, "#2E7D32", "#C62828" )` | — | Couleur selon le signe de `Gross Margin % variance`. |
| `Color OpEx variance` | `IF ( [OpEx variance] >= 0, "#2E7D32", "#C62828" )` | — | Couleur selon le signe de `OpEx variance`. |
| `Color Net Profit variance` | `IF ( [Net Profit variance] >= 0, "#2E7D32", "#C62828" )` | — | Couleur selon le signe de `Net Profit variance`. |
| `Color Variance` | `IF ( [Variance Value] >= 0, "#2E7D32", "#C62828" )` | — | Couleur selon le signe de `Variance Value` ; utilisée dans la matrice et le graphique d'écart par compte. |

## Mesures de contrôle (masquées)

| Mesure | Formule | Format | Rôle |
|---|---|---|---|
| `Check Variance` | `[Variance Value] - [Net Profit variance]` | — | Contrôle masqué : `Variance Value − Net Profit variance`, doit valoir **0** dans tous les contextes. |

## Bonnes pratiques appliquées

1. `DIVIDE` sans valeur de repli : renvoie BLANK (jamais du texte ou 0) quand le calcul est impossible.
2. `ABS` sur les charges pour l'affichage, et au dénominateur de `Variance %` pour conserver le sens de l'écart.
3. `CALCULATE` + filtre sur `Chart_of_Accounts[Category]` pour isoler chaque ligne du P&L.
4. Time intelligence uniquement sur `Dim_Date` (continue, marquée table de dates), jamais sur une date de table de faits.
5. Gardes `HASONEVALUE` sur `Revenue PM` (un seul mois) et `Revenue PY` (une seule année) pour éviter des totaux trompeurs.
6. Une mesure de couleur par écart, renvoyant un code hexadécimal, appliquée via *fx → Valeur du champ*.

## Valeurs de contrôle (sans filtre)

| Mesure | Réel | Budget | Écart |
|---|---|---|---|
| Revenue | 8 348 551 | 8 400 000 | −51 449 |
| COGS | 3 391 538 | 3 360 000 | −31 538 |
| Gross Margin | 4 957 013 | 5 040 000 | −82 987 |
| OpEx | 3 593 623 | 3 570 000 | −23 623 |
| **Net Profit** | **1 363 390** | **1 470 000** | **−106 610** |
| Gross Margin % | 59,4 % | 60,0 % | |
| Net Profit % | 16,3 % | 17,5 % | |

| Année | Revenue réel | Net Profit réel | Net Profit budget | Écart net |
|---|---|---|---|---|
| 2023 | 3 886 628 | 597 784 | 700 000 | −102 216 |
| 2024 | 4 461 923 | 765 606 | 770 000 | −4 394 |

Contrôles time intelligence : `Revenue actual` 2024-01 = 332 604 ; `Revenue MoM %` 2024-02 = +5,5 % ; `Revenue YoY %` 2024-01 = +6,4 % ; `Revenue YoY %` 2024 entier = +14,8 % ; `Revenue YTD actual` mars 2024 = 1 046 925.
