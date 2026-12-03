# アラート

アプリケーション（[Designer](../designer.md) や独自のカスタムプログラムなど）から Telegram メッセンジャー内のプライベートおよびパブリックのチャンネルまたはグループへメッセージを送信するためのサービスです。

設定するには:

1. [ボット認可プロセス](authorization.md) を完了します。

2. チャンネルまたはグループ（プライベートまたはパブリック）を作成します。

   ![Telegram チャンネルの作成](../../images/telegram-create-channel.png)
   ![Telegram でのチャンネル種別の選択](../../images/telegram-channel-type.png)

3. ボット [StockSharpBot](https://t.me/StockSharpBot) を追加します。

   ![Telegram へのボットの追加](../../images/telegram-add-bot.png)

4. 管理者にします。

   ![Telegram でボットを管理者に設定](../../images/telegram-make-admin.png)

5. 正常動作に必要な権限

   ![Telegram ボットの権限](../../images/telegram-bot-permissions.png)

6. チャンネルまたはグループに特別な単語 **activate** を書き込みます。

   ![Telegram でのチャンネル有効化](../../images/telegram-activate-channel.png)

7. 成功すると、応答を受け取ります。

   ![Telegram でのチャンネル有効化確認](../../images/telegram-channel-activated.png)

作成したチャンネルは、ストラテジーおよび取引ロボットで利用できるようになります。

  - [Designer](../designer.md) を使用する場合は、上部パネルのチャンネル一覧をクリックします。

  ![Designer リボンのチャンネル](../../images/designer-ribbon-channels.png)

  表示されるウィンドウには、ボットを有効化したすべてのチャンネルとグループの一覧が表示されます。

  ![Telegram のチャンネル一覧](../../images/telegram-list-channels.png)

  Telegram アイコンボタンを押すと、テストメッセージが送信されます。受信できれば、すべてが正しく設定されていることを意味します。

  ![Designer からのテストメッセージ送信](../../images/designer-test-message.png)

  *無料料金プランでは、StockSharp サイトに言及する行が追加されます。有料料金プランでは、この行は削除されます。*

ライブストラテジーの設定を開き、リモート設定で通知チャンネルを選択します。ストラテジーごとに異なる Telegram チャンネルを割り当てられます。

![Designer のリモート設定](../../images/designer-remote-settings.png)

- その他のプログラムでは、設定は [Designer](../designer.md) と同様に行います。たとえば [Hydra](../hydra.md) プログラムでは、[Hydra](../hydra.md) がサーバー上にある場合に、市場データダウンロードのエラーログを設定し、動作していない接続に関する情報を速やかに受け取ることができます。
- [Shell](../shell.md) または [S#](../api.md) の場合は、ストラテジーを Telegram サービスと連携させるコードを確認できます。

