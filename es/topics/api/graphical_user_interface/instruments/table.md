# Tabla de instrumentos

El componente `SecurityGrid` en Avalonia muestra instrumentos y los últimos datos de mercado en nivel 1. En una fila, se puede ver el código, el centro de negociación, el precio de la última operación y los precios de oferta y oferta mejores.

![Tabla del selector de instrumentos con precios y volúmenes de las mejores ofertas de compra y venta](../../../../images/gui-security-picker.png)

En la imagen, la tabla forma parte del [SecurityPicker](picker.md). La búsqueda y la lista de tipos situados encima de la tabla pertenecen al panel de selección. Si la aplicación ya ha seleccionado los instrumentos necesarios, incluya solo `SecurityGrid`.

## Rellenar la tabla

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:ui="using:StockSharp.Xaml"
             x:Class="Guide.QuotesView">
    <ui:SecurityGrid x:Name="Cotizaciones" />
</UserControl>
```

Primero, complete `Securities`, luego abra las columnas requeridas mediante sus claves constantes. Estas permanecen iguales independientemente del idioma de la interfaz. Una lista de instrumentos es suficiente para campos de referencia. Precios y volúmenes se reciben de forma separada.

```cs
using System.Collections.Generic;
using Avalonia.Controls;
using StockSharp.BusinessEntities;
using StockSharp.Messages;

namespace Guide;

public partial class QuotesView : UserControl
{
    public QuotesView()
    {
        InitializeComponent();
        foreach (var key in new[] { "LastTradePrice", "BestBidPrice",
            "BestBidVolume", "BestAskPrice", "BestAskVolume", "Volume" })
            Cotizaciones.ShowColumn(key);
    }

    public void LoadInstruments(IEnumerable<Security> instruments)
    {
        Cotizaciones.Securities.Clear();
        Cotizaciones.Securities.AddRange(instruments);
    }

    public void UpdateQuotes(IDictionary<Security, Level1ChangeMessage> changes)
        => Cotizaciones.ProcessLevel1(changes);
}
```

Llame a `LoadInstruments` en el hilo de interfaz de usuario. En `UpdateQuotes`, pase los cambios de cotización agrupados por instrumento desde la tabla. Por ejemplo, `Level1Fields.LastTradePrice` actualizará el precio de la última operación, y `Level1Fields.BestBidVolume` actualizará el volumen en la mejor oferta.

## Datos del conector

Si la aplicación recibe cotizaciones a través de [Conector](xref:StockSharp.Algo.Connector), puede asignarlas a la propiedad `Cotizaciones.MarketDataProvider` en lugar de llamar manualmente a `ProcessLevel1`. La tabla lee los valores disponibles y monitorea sus cambios. La aplicación se suscribe a los datos de mercado.

Si el código y el mercado están completos pero los precios faltan, verifique la suscripción específica para este mercado, asegurándose de que se reciban los campos relevantes de nivel 1 y de que se muestren las columnas correspondientes. Por ejemplo, `Cotizaciones.HideColumn("Volume")` oculta el volumen total mientras mantiene los volúmenes de las mejores ofertas. La fila actual está accesible a través de `SelectedSecurity`, y todas las filas seleccionadas a través de `SelectedSecurities`.
