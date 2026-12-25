# 最大出来高戦略

自分の要素に[ティック](../strategies/using_visual_designer/elements/data_sources/ticks.md)を送信します。1分の開始時刻、最大出来高、取引価格を保存します。条件 `tick.Volume <= _maximum` により、最大値以下（含む）の値をスキップします。確認のため、一時的に `tick.Volume < _maximum` に置き換えます。出来高が等しい場合に、デバッガに追加のブレークポイントが表示されるはずです。取引注文は経験に必要ありません。

> [!Video https://www.youtube.com/embed/gxKu3rX8_28]
