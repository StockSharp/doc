# Selector de instrumentos

Agregue `SecurityPicker` si el usuario necesita buscar un instrumento por código y seleccionar una o más filas. En Avalonia, este componente combina una barra de búsqueda, filtros y [la tabla de instrumentos](table.md).

![Buscador sobre la lista de acciones con precios de la última operación, de compra y de venta](../../../../images/gui-security-picker.png)

La imagen muestra **Todo** en el filtro de tipo. Introduzca `AAPL` y verifique el mercado en los resultados. Los instrumentos en mercados diferentes pueden compartir un símbolo. Para filtrar por mercado, active `ShowBoardFilter` y establezca `BoardFilter`.

## Seleccionar una sola fila

En modo `None`, la selección múltiple está desactivada. El usuario puede seleccionar aún un solo instrumento. El parámetro `ShowCommonStatColumns` también muestra las columnas correspondientes a la última operación y las mejores ofertas.

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:ui="using:StockSharp.Xaml"
             x:Class="Guide.InstrumentPicker">
    <DockPanel>
        <TextBlock x:Name="CurrentCode" DockPanel.Dock="Bottom" />
        <ui:SecurityPicker x:Name="Picker" SelectionMode="None"
                           ShowTypeFilter="True" ShowCommonStatColumns="True" />
    </DockPanel>
</UserControl>
```

Pase la lista de activos con una sola llamada `SetSecurities`. Cuando el usuario selecciona una fila, el manejador `SecuritySelected` muestra el identificador debajo de la tabla. Cuando la selección se elimina, borra la etiqueta.

```cs
using System;
using System.Collections.Generic;
using Avalonia.Controls;
using StockSharp.BusinessEntities;

namespace Guide;

public partial class InstrumentPicker : UserControl, IDisposable
{
    public InstrumentPicker()
    {
        InitializeComponent();
        Picker.SecuritySelected += OnSelected;
    }

    public Security Selected => Picker.SelectedSecurity;

    public void LoadInstruments(IEnumerable<Security> instruments)
        => Picker.SetSecurities(instruments);

    private void OnSelected(Security instrument)
        => CurrentCode.Text = instrument?.Id ?? string.Empty;

    public void Dispose()
    {
        Picker.SecuritySelected -= OnSelected;
        Picker.Dispose();
    }
}
```

Llame a `Dispose` cuando cierre la vista de forma permanente. Lea `Picker.SelectedSecurity` para obtener la selección actual. Asignar la propiedad en código puede omitir el manejador para las selecciones del usuario.

## Buscar y actualizar la lista

- `SearchText` establece la consulta de búsqueda y `SecurityTypeFilter` establece el tipo de instrumento. `FilteredSecurities` contiene las filas que coinciden con ambos filtros.
- Para seleccionar varias filas, establezca `SelectionMode="Row"` y lea `SelectedSecurities`. La selección de varias celdas está disponible en modo `Cell`.
- `AddSecurity` y `RemoveSecurity` modifican lista local de instrumentos uno a uno. Para excluir instrumentos específicos de los resultados, use `ExcludeSecurities`.
- Si la aplicación gestiona los datos de referencia, puede asignar un `SecurityProvider`. Las cotizaciones del mercado son gestionadas por un `MarketDataProvider` independiente. Para mostrar datos que ya ha recibido la aplicación, use `ProcessLevel1`.
- `ShowCommonOptionColumns` abre los campos de opción, incluyendo el strike y la volatilidad. Para acceder a la tabla anidada, use `UnderlyingGrid`.

Para WPF, un ejemplo de carga de instrumentos en [SecurityPicker](xref:StockSharp.Xaml.SecurityPicker) se encuentra en `Samples/01_Basic/01_ConnectAndDownloadInstruments`.
