# Tabla de edición de propiedades de objetos

`PropertyGridEx` en Avalonia crea una tabla basada en las propiedades del objeto pasado a `SelectedObject`. A la izquierda se muestran los nombres de propiedad, y a la derecha los editores de valor. El tipo de editor depende del tipo de propiedad. Por ejemplo, para un mercado se puede seleccionar un valor de una lista, y para un tick de precio se puede introducir un número.

![Tabla avanzada de propiedades de AAPL con búsqueda y los grupos General y Derivados](../../../images/gui-property-data-grid.png)

En la imagen, el modo extendido está activado. Haga clic en **Configuraciones básicas** para mantener los campos frecuentemente utilizados. El enlace superior a la tabla indica el modo al que puede cambiar. Amplíe **Identificador externo** para ver los códigos de instrumento en diferentes sistemas.

## Mostrar las propiedades de un instrumento

Agregue una tabla al marcado de la vista. En el ejemplo, se incluyen explícitamente la búsqueda y la descripción de la propiedad seleccionada.

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:pg="using:StockSharp.Xaml.PropertyGrid"
             x:Class="Guide.InstrumentProperties">
    <pg:PropertyGridEx x:Name="Properties" ShowSearchBox="True"
                       ShowDescription="True" IsCategorized="True" />
</UserControl>
```

Pase el instrumento de la lista de referencias de la aplicación. Para ver el diseño como se muestra en la captura de pantalla, cambie al modo avanzado **después** de asignar el objeto. Al cambiar de objeto, la tabla vuelve a evaluar si el objeto tiene propiedades básicas.

```cs
using Avalonia.Controls;
using StockSharp.BusinessEntities;

namespace Guide;

public partial class InstrumentProperties : UserControl
{
    public InstrumentProperties()
    {
        InitializeComponent();
        Properties.PropertyValueChanged += (_, _) => IsModified = true;
    }

    public bool IsModified { get; private set; }
    public bool CanSave => IsModified && !Properties.HasValidationErrors;

    public void ShowInstrument(Security instrument)
    {
        Properties.SelectedObject = instrument;
        Properties.IsBasicMode = false;
        IsModified = false;
    }
}
```

`IsModified` en el ejemplo rastrea las modificaciones. La tabla edita directamente la instancia pasada. Si un diálogo requiere un botón **Cancelar**, pase a la tabla una copia de trabajo y transfiera los cambios de regreso al objeto original solo después de la confirmación.

## Seleccionar campos y editores

- `UseBasicSettings` selecciona el modo según los atributos. Establezca `false` para mostrar siempre todos los campos. El [ejemplo con dos modos](editors/basic_adv_properties_panel.md) explica cómo marcar las propiedades básicas.
- `HiddenProperties` excluye las propiedades especificadas, `IsReadOnly` impide la edición. `SearchText` establece la cadena de búsqueda de forma programática.
- `SecurityProvider`, `ExchangeInfoProvider` y `PortfolioProvider` definen fuentes de instrumentos, datos de referencia de mercados y portafolios. Para un conjunto listo de portafolios, puede utilizar `Portfolios`.
- Los editores integrados trabajan con [instrumentos](xref:StockSharp.BusinessEntities.Security), [portafolios](xref:StockSharp.BusinessEntities.Portfolio), [mercados](xref:StockSharp.BusinessEntities.ExchangeBoard), [unidades de medida](xref:StockSharp.Messages.Unit), enumeraciones, fechas y intervalos de tiempo. Los editores personalizados pueden conectarse a través de `EditorProviders`.
- Para una verificación adicional, establezca un `ValueValidator`. Suscribase a `ValidationChanged` si la disponibilidad del comando depende de `HasValidationErrors`.

Un ejemplo de uso de [PropertyGridEx](xref:StockSharp.Xaml.PropertyGrid.PropertyGridEx) en una ventana WPF se encuentra en `Samples/06_Strategies/10_LiveTerminal/StrategyEditWindow.xaml`.
