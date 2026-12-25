# Создание собственного кубика

Аналогично созданию [кубика из схемы](../../using_visual_designer/composite_elements.md) можно создать свой кубик на основе C# кода. Такой кубик будет более функциональным, чем кубик из схемы.

Для создания кубика из кода, необходимо создать его в папке **Собственные элементы**:

![Designer элемент с исходным кодом 00](../../../../../images/designer-source-code-elem-00.png)

В приведённом ниже примере кубик наследуется от класса [DiagramExternalElement](xref:StockSharp.Diagram.DiagramExternalElement) и выглядит следующим образом:

```cs
/// <summary>
/// Пример элемента диаграммы показывает использование входных и выходных сокетов.
/// 
/// https://doc.stocksharp.com/topics/Designer_Combine_Source_code_and_standard_elements.html
/// </summary>
public class EmptyDiagramElement : DiagramExternalElement
{
	private readonly DiagramElementParam<int> _minValue;

	public EmptyDiagramElement()
	{
		// пример свойства, показывающий создание параметров
	
		_minValue = AddParam("MinValue", 10)
			.SetBasic(true) // сделать параметр видимым в базовом режиме
			.SetDisplay("Параметры", "Мин. значение", "Описание параметра минимального значения", 10);
	}

	// выходные сокеты — это события, помеченные атрибутом DiagramExternal

	[DiagramExternal]
	public event Action<Unit> Output1;

	[DiagramExternal]
	public event Action<Unit> Output2;

	// раскомментируйте, чтобы метод Process вызывался при каждом новом аргументе
	// (не нужно ждать получения всех входных аргументов)
	//public override bool WaitAllInput => false;

	// входные сокеты — это параметры методов, помеченные атрибутом DiagramExternal

	[DiagramExternal]
	public void Process(CandleMessage candle, Unit diff)
	{
		var res = candle.ClosePrice + diff;

		if (diff >= _minValue.Value)
			Output1?.Invoke(res);
		else
			Output2?.Invoke(res);
	}

	public override void Start()
	{
		base.Start();

		// добавить логику перед запуском
	}

	public override void Stop()
	{
		base.Stop();

		// добавить логику после остановки
	}

	public override void Reset()
	{
		base.Reset();

		// добавить логику сброса внутреннего состояния
	}
}
```

В данном коде кубик имеет два входящих сокета и два исходящих. Входящие сокеты определяются путем применения атрибута [DiagramExternalAttribute](xref:StockSharp.Diagram.DiagramExternalAttribute) к методу:

```cs
[DiagramExternal]
public void Process(CandleMessage candle, Unit diff)
```

Исходящие сокеты определяются путем применения атрибута к событию. В примере кубика таких событий два:

```cs
[DiagramExternal]
public event Action<Unit> Output1;

[DiagramExternal]
public event Action<Unit> Output2;
```

Поэтому исходящих сокетов будет также два.

Дополнительно показано как сделать свойство у кубика:

```cs
_minValue = AddParam("MinValue", 10)
	.SetBasic(true) // сделать параметр видимым в базовом режиме
	.SetDisplay("Параметры", "Мин. значение", "Описание параметра минимального значения", 10);
```

При использовании класса [DiagramElementParam](xref:StockSharp.Diagram.DiagramElementParam`1) автоматически используется подход сохранения и восстановления настроек.

Свойство **MinValue** помечено как basic, и оно будет видно в режиме [Базовые свойства](../../using_visual_designer/diagram_panel.md).

Закомментированное свойство [WaitAllInput](xref:StockSharp.Diagram.DiagramExternalElement.WaitAllInput) отвечает за время вызова метода со входящими сокетами:

```cs
//public override bool WaitAllInput => false;
```

Если раскомментировать свойство, то метод **Process** будет вызываться всегда, как только придёт хотя бы одно значение (в случае примера это или свеча, или числовое значение).

Чтобы добавить получившийся кубик на схему, необходимо в палитре в разделе **Собственные элементы** выбрать созданный кубик:

![Designer элемент с исходным кодом 01](../../../../../images/designer-source-code-elem-01.png)

> [!WARNING] 
> Кубики из C# кода невозможно использовать в стратегиях, созданных на C# коде. Их возможно использовать только в стратегиях, созданных [из кубиков](../../using_visual_designer.md).

## Как проверить два выхода одного кубика

Сделайте копию примера и назовите её `Split`. Добавьте параметр `Limit` для каждого экземпляра. На вход подайте свечу. Вычислите модуль разности цен закрытия и открытия. Если результат больше или равен порогу, передайте его через первый выход, иначе через второй.

1. Скомпилируйте кубик. Из **Собственных элементов** перенесите его на схему дважды. Соедините оба входа с одним источником пятиминутных свечей.
2. У верхнего экземпляра задайте порог 0,20, у нижнего 0,30. Поставьте точки останова на первом выходе верхнего и втором выходе нижнего кубика. Для обеих точек задайте минимум и максимум 0,20.
3. Запустите бэктест. В примере использованы акции Сбербанка и минутная история за 2 декабря 2021 года. При размере тела свечи 0,20 сработает верхний кубик. Нажмите **Продолжить**. На той же свече остановка произойдёт на нижнем выходе второго кубика.

![Один источник свечей и два экземпляра Split. Остановка на втором выходе при пороге 0,30](../../../../../images/designer-split-two-limits.png)

Измените нижний порог на 0,20 и повторите проверку. При равенстве сработает первый выход. На втором выходе для этого значения остановки больше не будет.

## См. также

[Создание индикатора](create_own_indicator.md)
