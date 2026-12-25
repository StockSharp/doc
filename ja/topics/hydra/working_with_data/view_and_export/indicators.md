# インジケーター

表示されたパネルで、銘柄と対象の時間範囲を選択し、インジケーターを構築する元となるデータ型を指定し、[インジケーター](../../../api/indicators/list_of_indicators.md) とそのパラメーターを設定してから、![Hydra 検索ボタン](../../../../images/hydra-find.png) ボタンをクリックします:

![Hydra インジケーターをエクスポート](../../../../images/hydra-export-indicator.png)

値のチャートを表示するには、![Hydra ローソク足](../../../../images/hydra-candles.png) ボタンをクリックするだけです。

![Hydra インジケーター表示をエクスポート](../../../../images/hydra-export-indicator-view.png)

受信した値は [必要な形式へエクスポート](../export_data.md) できます。

## 計算検証

3周期のSMAでは、最初の3つの終値を合計し、3で割る。2番目の完全な値では、最初の終値を除外し、4番目の終値を加算する。ローソク足の時間でポイントを一致させる。5分間から15分間への切り替えにおいて、同じ3周期が15分から45分に相当するようになる。

![SMA の設定と時刻ごとの値](../../../../images/hydra-indicator-values.png)
