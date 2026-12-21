# Mini-projet ML3 : prédire le départ client (Telco churn)

**Question** : quels clients risquent de partir le mois prochain, pour cibler une campagne de rétention ? **Métrique principale** : average precision (courbe précision-rappel).
**Auteurs** : Karl Mariani (binôme à compléter). **Assistant IA** : Claude (Anthropic), utilisé pour le code et la rédaction, vérifié par les auteurs (voir rapport, annexe C).

## Exécution (durée indicative : 4 à 8 min, CPU)
```
pip install -r requirements.txt
mkdir -p data/raw && curl -L -o data/raw/Telco-Customer-Churn.csv https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv
python src/run_all.py      # audit, enrichissement, CV, réglage, test, SHAP -> results/
python src/make_report.py  # data_card, audit, rapport PDF
```
Le SHA-256 attendu du CSV est dans `data/data_card.md`. Graine unique : 42.

## Arborescence
`data/` (data_card, dictionnaire, audit, journaux), `results/` (results_cv.csv, results_test.csv, search/, splits/, figures/, pipeline_final.joblib, results.json), `src/`, `report/rapport_ML3.pdf`.
