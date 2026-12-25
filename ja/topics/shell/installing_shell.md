# Shell のインストール

[アプリのインストールと削除](../installer/install_and_remove_apps.md)。

## ビルドを確認する方法

アプリケーションをインストールしたディレクトリから Shell を起動します。**エミュレーション**を開き、トップパネルの緑色の**+**をクリックします。**テンプレート**ウィンドウで、最後の数行を確認します。ビルトインエディタのパッケージ内では、4つの事前作成された戦略の後に、C#、F# および Python が表示されます。

![C# と Strategy.cs を選択した Shell テンプレート](../../images/shell-code-templates.png)

4つの事前作成された戦略しか表示されていない場合、ショートカットを起動するエクスイキュブルファイルを確認してください。以前のバージョンのテンプレートでは、このような戦略が提供されていませんでした。SMA（移動平均）を実行するには、エディタを含まないバージョンのみが必要です。デバッグを行うには、エディタを含むビルドが必要です。

## ソースコードから実行する

Visual Studio Code にプロジェクトのルートフォルダを開きます。このフォルダからのターミナルで Avalonia プロジェクトのコマンドを実行します。ビルドには .NET 10 SDK が必要です。

```console
dotnet build Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
dotnet run --no-build --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
```

実行中のコピーのダイアグラムを確認してください。2つのShellのコピーでは、保存された接続、戦略、引価パスが異なります。[過去データでの最初のテスト](quick_start.md)では、ブローカー接続は不要です。
