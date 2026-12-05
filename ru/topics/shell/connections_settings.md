# Настройки подключения

Настройка подключений в S# Shell включает выбор коннекторов и задание параметров соединения. Общее руководство Designer ниже объясняет работу с окном настроек подключений.

См. [Настройки подключения](../designer/connections_settings.md)

## Добавление коннектора из NuGet

Найдите пакет нужной биржи или брокера на [NuGet.org](https://www.nuget.org/). Для пакетов из закрытого каталога StockSharp добавьте источник `https://nuget.stocksharp.com/x/v3/index.json` и настройте вход. [Настройка NuGet](../api/setup.md)

В менеджере пакетов NuGet в Visual Studio или Rider выберите проект `Shell.Avalonia` и нужный источник, затем установите пакет коннектора. Команды ниже добавляют коннектор Interactive Brokers и запускают Shell. Выполните их из корня исходников Shell. [Пакет Interactive Brokers](https://www.nuget.org/packages/StockSharp.InteractiveBrokers)

```sh
dotnet package add StockSharp.InteractiveBrokers --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
dotnet run --project Shell.Avalonia/Shell.Avalonia/Shell.Avalonia.csproj
```

В Shell откройте **Настройки подключения**, нажмите **+** и выберите новый коннектор. Заполните параметры соединения. [Настройки коннекторов](connections_settings/connector_settings.md)
