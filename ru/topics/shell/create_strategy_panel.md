# Создание собственных панелей для стратегий

У каждой стратегии в [Shell](../shell.md) есть две панели: панель настройки в области [Эмуляция](user_interface/emulation.md) и панель наблюдения в области [Реал\-тайм](user_interface/real_time.md). По умолчанию обе \- общие: таблица параметров и, для эмуляции, вкладка с настройками истории. Собственная панель нужна, когда стратегии есть что показать сверх этого.

## Заготовка

Панели лежат в `Shell.Avalonia/Shell.Avalonia/Views/Strategies/`. Собственная \- это обычный `UserControl` Avalonia, внутри которого используется одна из двух общих панелей:

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:views="using:Shell.Views.Strategies"
             xmlns:strategies="using:Shell.ViewModels.Strategies"
             x:Class="Shell.Views.Strategies.MyTestingView"
             x:DataType="strategies:StrategyDraftViewModel">
  <views:TestingView Header="Моя стратегия, тестирование" />
</UserControl>
```

`TestingView` \- панель настройки, `MonitoringView` \- панель наблюдения. Свойство `Header` \- это подпись, которой панель называет себя в своей строке заголовка.

Контекстом данных панели всегда является `StrategyDraftViewModel` \- та самая модель, которую редактирует пользователь. Через неё доступны название стратегии, её параметры, настройки прогона и текущее состояние, поэтому собственные элементы привязываются к ней напрямую, без обращения к главному окну.

## Привязка панели к стратегии

Какая панель показывается для какой стратегии, решает `StrategyDraftViewLocator`. Там перечислены пары «область \+ вид шаблона \- панель»:

```cs
public Control Build(object data)
	=> data switch
	{
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Backtest, TemplateKind: StrategyTemplateKinds.Sma } => new SmaTestingView(),
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Realtime, TemplateKind: StrategyTemplateKinds.Sma } => new SmaMonitoringView(),
		// Здесь обработайте остальные типы шаблонов.
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Backtest } => new TestingView(),
		StrategyDraftViewModel { WorkspaceKind: StrategyWorkspaceKinds.Realtime } => new MonitoringView(),
		_ => null,
	};
```

Две последние строки \- это и есть панели по умолчанию: стратегия, для которой ничего не добавлено, получает их.

## Счётчик без ручного обновления

Для [стратегии пробоя](create_strategy.md) добавьте отдельный вариант перед общим `Backtest`. Проверьте два свойства модели, чтобы панель использовалась только для этого шаблона в эмуляции.

```cs
StrategyDraftViewModel
{
    WorkspaceKind: StrategyWorkspaceKinds.Backtest,
    TemplateTypeId: BuiltInStrategyTemplates.BreakoutTypeId,
} => new BreakoutTestingView(),
```

В первой строке сетки привяжите текстовые блоки к `Name` и `Performance.Trades`. Во второй разместите `TestingView`. После остановки сравните число с колонкой **Количество сделок**. Во время расчёта обновления могут приходить в разные моменты. Нажмите шестерёнку у обычной SMA. Над параметрами нет дополнительной строки. Вернитесь к стратегии пробоя через её шестерёнку. Счётчик снова показывает результат этого экземпляра.

![У пробоя 564 сделки в заголовке и в таблице, у соседней SMA отдельный результат](../../images/shell-breakout-repeat.png)

Для проверки через [DesktopDriver](../mcp/desktop_driver.md) присвойте текстовому блоку `AutomationProperties.AutomationId="LessonTrades"`. Найдите его через `ui_find`. В ответе `ui_snapshot` прочитайте `state.text.value`. Сопоставьте число с `TradesCount` нужной строки в `ui_grid_rows` после остановки. У вновь созданного экземпляра до запуска значение равно нулю.

## Как вывести свечи и среднюю

Класс стратегии может реализовать `IShellStrategyChartSource`. Метод `PrepareChart` получает график от Shell. Добавьте на одну область свечи через `AddCandles()` и среднюю через `AddIndicator(average)`.

В обработчике свечи сформируйте данные и отправьте их графику одним вызовом. Для свечи и точки индикатора используйте одно время.

```cs
var value = average.Process(candle);
var data = chart.CreateData();
var group = data.Group(candle.OpenTime).Add(candles, candle);

if (average.IsFormed)
    group.Add(line, value);

chart.Draw(data);
```

На запуске сбрасывайте состояние индикатора. В `ReleaseChart` освободите ссылки на элементы и график. В примере средняя используется только для отображения. В примере на мартовской истории BTCUSDT с интервалом 15 минут первое значение SMA(20) равно 61 310,105. Сложите первые 20 цен закрытия и разделите на 20. Точка относится к свече 04:45 UTC 1 марта, её значение известно после закрытия свечи.

Запустите **тот же экземпляр** повторно. В легенде должны остаться одна серия свечей и одна линия. В обоих расчётах получилось по 2 879 свечей, 2 860 значений средней и 564 исполнения. При проверке сделок совпали время, направление, цена и объём каждой операции.

![Свечи и оранжевая линия SMA 20 на общей области графика](../../images/shell-custom-chart-00.png)

## Что показывать не нужно

График сделок, статистику, кривую доходности, заявки и собственные сделки рисовать в своей панели не нужно \- это отдельные панели рядом, и они наполняются сами для любой стратегии.

## См. также

[Создание собственной стратегии](create_strategy.md)
