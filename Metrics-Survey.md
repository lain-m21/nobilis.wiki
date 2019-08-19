# Pointwise Metrics
各アイテム<img src="https://latex.codecogs.com/gif.latex?\inline&space;i" />にラベル（適応度）<img src="https://latex.codecogs.com/gif.latex?\inline&space;y_i" />が付随しており、その値を用いて評価する。

## Binary <img src="https://latex.codecogs.com/gif.latex?\inline&space;y_i\in\{0,1\}" />の場合

- MAP
- MRR
- Hits
- Precision@k
- Recall@k
- F1@k
- ROC curve and AUC
- Offline-CTR (y=1なアイテムをk位までに出せたクエリの割合） ※自前の評価

## Multi-label <img src="https://latex.codecogs.com/gif.latex?\inline&space;y_i\in[1,2,\cdots]" />の場合

- DCG (※適合度の定義によりバリエーションあり[参考](http://szdr.hatenablog.com/entry/2017/02/24/235539))
- NDCG
- MSE, RMSE, MAEなどRegressionのMetrics


# Listwise Metrics
正しいランキングと予測されたランキングだけから計算されるMetrics

- 順位相関係数
- 


#参考

- https://en.wikipedia.org/wiki/Evaluation_measures_(information_retrieval)



