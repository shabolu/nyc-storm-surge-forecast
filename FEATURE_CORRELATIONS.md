# Какие признаки важны для CatBoost

![Важность всех 29 признаков CatBoost](docs/figures/feature-correlations/catboost-feature-importance.png)

Чем длиннее столбик, тем сильнее прогноз обученной модели в среднем меняется в зависимости от признака. CatBoost распределяет **100 баллов** между всеми 29 признаками. На графике показаны все признаки, включая признаки с нулевой важностью. [Как CatBoost считает важность](https://catboost.ai/docs/en/concepts/fstr#predictionvalueschange)

Для нашей модели важнее всего **delta_now_m (27,2)** и **delta_lag_1h_m (12,6)**. Из погодных признаков первым идёт **wind_east_ms (7,3)**.

[Код и результаты модели](nyc_catboost.ipynb)
