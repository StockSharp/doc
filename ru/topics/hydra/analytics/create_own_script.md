# Создание скрипта

**Аналитика** позволяет создавать свои собственные скрипты. Для примера рассмотрим готовый скрипт **ChartDrawScript**, демонстрирующий возможности построения графиков:

```cs
namespace StockSharp.Algo.Analytics
{
	/// <summary>
	/// Аналитический скрипт показывает возможности рисования графиков.
	/// </summary>
	public class ChartDrawScript : IAnalyticsScript
	{
		Task IAnalyticsScript.Run(ILogReceiver logs, IAnalyticsPanel panel, SecurityId[] securities, DateTime from, DateTime to, IStorageRegistry storage, IMarketDataDrive drive, StorageFormats format, DataType dataType, CancellationToken cancellationToken)
		{
			if (securities.Length == 0)
			{
				logs.LogWarning("Нет инструментов.");
				return Task.CompletedTask;
			}

			var lineChart = panel.CreateChart<DateTimeOffset, decimal>();
			var histogramChart = panel.CreateChart<DateTimeOffset, decimal>();

			foreach (var security in securities)
			{
				// остановить расчёт, если пользователь отменил выполнение скрипта
				if (cancellationToken.IsCancellationRequested)
					break;

				var candlesSeries = new Dictionary<DateTimeOffset, decimal>();
				var volsSeries = new Dictionary<DateTimeOffset, decimal>();

				// получение хранилища свечей
				var candleStorage = storage.GetCandleMessageStorage(security, dataType, drive, format);

				foreach (var candle in candleStorage.Load(from, to))
				{
					// заполнить серии
					candlesSeries[candle.OpenTime] = candle.ClosePrice;
					volsSeries[candle.OpenTime] = candle.TotalVolume;
				}

				// нарисовать серии на графике как линию и гистограмму
				lineChart.Append($"{security} (закрытие)", candlesSeries.Keys, candlesSeries.Values, DrawStyles.DashedLine);
				histogramChart.Append($"{security} (объем)", volsSeries.Keys, volsSeries.Values, DrawStyles.Histogram);
			}

			return Task.CompletedTask;
		}
	}
}

```

## Обзор

Этот скрипт предназначен для построения графиков на основе данных о ценах и объемах финансовых инструментов за определенный временной промежуток. Он реализует интерфейс [IAnalyticsScript](xref:StockSharp.Algo.Analytics.IAnalyticsScript), который определяет контракт для любого аналитического скрипта, который может быть выполнен в программе **Гидра**.

## Интерфейс `IAnalyticsScript`

Интерфейс [IAnalyticsScript](xref:StockSharp.Algo.Analytics.IAnalyticsScript) гарантирует, что любой реализующий аналитический скрипт будет иметь метод [Run](xref:StockSharp.Algo.Analytics.IAnalyticsScript.Run(Ecng.Logging.ILogReceiver,StockSharp.Algo.Analytics.IAnalyticsPanel,StockSharp.Messages.SecurityId[],System.DateTime,System.DateTime,StockSharp.Algo.Storages.IStorageRegistry,StockSharp.Algo.Storages.IMarketDataDrive,StockSharp.Algo.Storages.StorageFormats,StockSharp.Messages.DataType,System.Threading.CancellationToken)), который является необходимым для выполнения аналитических операций скрипта.

### Метод `Run`

Метод [Run](xref:StockSharp.Algo.Analytics.IAnalyticsScript.Run(Ecng.Logging.ILogReceiver,StockSharp.Algo.Analytics.IAnalyticsPanel,StockSharp.Messages.SecurityId[],System.DateTime,System.DateTime,StockSharp.Algo.Storages.IStorageRegistry,StockSharp.Algo.Storages.IMarketDataDrive,StockSharp.Algo.Storages.StorageFormats,StockSharp.Messages.DataType,System.Threading.CancellationToken)) является точкой входа аналитического скрипта, где выполняется фактическая обработка данных и аналитические операции.

#### Параметры:

- `logs`: Принимает экземпляр [ILogReceiver](xref:Ecng.Logging.ILogReceiver) для ведения журнала в скрипте.
- `panel`: Предоставляет [IAnalyticsPanel](xref:StockSharp.Algo.Analytics.IAnalyticsPanel), который является элементом пользовательского интерфейса для построения графиков и вывода результатов.
- `securities`: Массив [SecurityId](xref:StockSharp.Messages.SecurityId), идентифицирующий финансовые инструменты для анализа.
- `from`: Дата начала диапазона данных для анализа.
- `to`: Дата окончания диапазона данных для анализа.
- `storage`: Экземпляр [IStorageRegistry](xref:StockSharp.Algo.Storages.IStorageRegistry), позволяющий доступ к хранилищу рыночных данных.
- `drive`: Представляет [IMarketDataDrive](xref:StockSharp.Algo.Storages.IMarketDataDrive) для указания местоположения хранения рыночных данных.
- `format`: Значение [StorageFormats](xref:StockSharp.Algo.Storages.StorageFormats), указывающее формат рыночных данных.
- `dataType`: [DataType](xref:StockSharp.Messages.DataType), описывающий тип запрашиваемых рыночных данных и дополнительные параметры (например, тайм-фрейм свечей).
- `cancellationToken`: [CancellationToken](xref:System.Threading.CancellationToken), наблюдающий за запросами отмены.

#### Возвращает:

- [Task](xref:System.Threading.Tasks.Task), представляющий асинхронную операцию аналитического скрипта.

## Детали реализации

Класс `ChartDrawScript` конкретно обрабатывает рыночные данные для каждой предоставленной ценной бумаги. Он создает два типа графиков: линейный график для цен закрытия и гистограмму для данных объемов.

### Основные этапы обработки:

1. Проверить наличие инструментов для обработки. Если их нет, залогировать предупреждение и завершить задачу.
2. Создать линейный график и гистограмму, используя метод [IAnalyticsPanel.CreateChart](xref:StockSharp.Algo.Analytics.IAnalyticsPanel.CreateChart``2).
3. Итерировать по каждой ценной бумаге и проверять запросы на отмену.
4. Получить хранилище свечей, используя метод `storage.GetCandleMessageStorage`.
5. Загрузить данные свечей в указанном диапазоне дат.
6. Заполнить словари серий данными времени открытия, соответствующими ценами закрытия и общими объемами.
7. Нарисовать данные серий на графиках, используя методы `lineChart.Append` и `histogramChart.Append`.

Скрипт использует стили, такие как [DrawStyles.DashedLine](xref:Ecng.Drawing.DrawStyles.DashedLine) для линейного графика и [DrawStyles.Histogram](xref:Ecng.Drawing.DrawStyles.Histogram) для гистограммы, чтобы визуально различать разные представления данных.

Реализуя [IAnalyticsScript](xref:StockSharp.Algo.Analytics.IAnalyticsScript), класс `ChartDrawScript` позволяет интегрировать подход к выполнению настраиваемых аналитических скриптов, делая его универсальным инструментом для трейдеров и аналитиков, использующих платформу StockSharp.

## Результат выполнения

![Создание скрипта](../../../images/hydra-analytics-chart.png)

## Как сверить варианты на разных языках

Нажмите **+** в панели **Аналитика**. В окне создания скрипта выберите вкладку языка и один и тот же шаблон. В примере **Объём внутри дня** доступны варианты на C#, F# и Python.

![Выбор языка и шаблона скрипта аналитики](../../../images/hydra-script-languages.png)

Для каждого варианта установите одинаковые инструмент, интервал, даты и диск. Проверьте активную вкладку, поскольку у трёх экземпляров может быть одно имя. Сначала сравните результаты по времени, затем отсортируйте по объёму. Для ручной проверки одного полного часа сложите объёмы двенадцати пятиминутных свечей. Если не запускается только вариант Python, проверьте окружение Python и доступность подключаемых сборок.
