# コントロールパネル

Telegram ボットを介して取引ストラテジーとロボットを管理するためのサービスです。

設定するには、事前に [ボット認可プロセス](authorization.md) を実行します。

その後、ボットを使用できるようになります。次に、ボットがストラテジーを認識し始めるようにするには、次の操作が必要です。

 - [Designer](../designer.md) プログラムを使用する場合は、クラウド パネルでリモートモードを有効にします。

  ![コントロールパネル 01](../../images/designer-ribbon.png)

  ライブモードで実行されるすべてのストラテジーは自動的に Telegram ボットに転送され、スマートフォンから制御できるようになります。

  [StockSharpBot](https://t.me/StockSharpBot) で /apps コマンドを選択し、すべてのプログラム一覧を表示します。

  ![コントロールパネル 02](../../images/telegram-control-apps.png)

  目的のプログラムを選択すると、ストラテジーとその制御項目を確認できます。

  ![コントロールパネル 03](../../images/telegram-control-app.png)

  ![コントロールパネル 04](../../images/telegram-control-strategies.png)

  ![コントロールパネル 05](../../images/telegram-control-strategy.png)

 - [Shell](../shell.md) を使用する場合は、メインウィンドウのコマンドバーで **リモートで** スイッチをオンにし、必要なストラテジーの設定でリモート管理を許可します。詳しくは [リモート管理](../shell/remote_control.md) セクションで説明しています。
 - [Hydra](../hydra.md) を使用する場合は、[Designer](../designer.md) と同様の操作を行います。[Hydra](../hydra.md) との連携により、市場データのダウンロードを管理し、数量統計を監視できます。

  ![コントロールパネル 06](../../images/telegram-hydra.png)
  ![コントロールパネル 07](../../images/telegram-hydra-statistics.png)

 - [S#](../api.md) を使用する場合は、[Shell](../shell.md) のコードを使用して連携できます。[S#](../api.md) はクロスプラットフォームであるため、ロボットは任意のオペレーティングシステムで実行できます。
