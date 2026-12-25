# Ventana de selección de portafolios

En Avalonia, la ventana `PortfolioPickerWindow` se abre sobre la ventana padre y devuelve el [cartera](xref:StockSharp.BusinessEntities.Portfolio) seleccionado. El usuario puede comparar las cantidades iniciales, actuales y bloqueadas antes de confirmar la selección.

![Selección entre cinco carteras por nombre y saldos de efectivo](../../../../images/gui-portfolio-picker-window.png)

Introduzca parte del nombre en el campo **Búsqueda**. Por ejemplo, buscar `Main` entre los elementos listados encontrará `Main Account`. El contador superior de la tabla muestra cuántas filas han pasado el filtro. Haga doble clic en una fila o selecciónela y haga clic en **OK**.

## Obtener la cartera seleccionada en Avalonia

Pase los portafolios disponibles al método `SetPortfolios`. Si ya existe un portafolio seleccionado en la aplicación, asigne dicho portafolio a `SelectedPortfolio` tras llenar la lista. La ventana devuelve el resultado a través de `ShowDialog<Portfolio>`. Si ocurre una cancelación, el resultado es `null`, por lo que la selección anterior se mantiene en el ejemplo.

```cs
using System.Collections.Generic;
using System.Threading.Tasks;
using Avalonia.Controls;
using StockSharp.BusinessEntities;
using StockSharp.Xaml;

namespace Guide;

public static class PortfolioSelection
{
    public static async Task<Portfolio> ChooseAsync(
        Window owner, IEnumerable<Portfolio> available, Portfolio current)
    {
        using var dialog = new PortfolioPickerWindow();
        dialog.SetPortfolios(available);
        dialog.SelectedPortfolio = current;

        var selected = await dialog.ShowDialog<Portfolio>(owner);
        return selected ?? current;
    }
}
```

Llame a `await PortfolioSelection.ChooseAsync(this, portfolios, current)` desde el manejador de la ventana principal. Al abrir por primera vez sin un portfolio seleccionado, puede pasar `null`. En este caso, tras la cancelación, la selección permanecerá vacía.

Para recibir portafolios de un proveedor, configure `PortfolioProvider`. Para gestionar la lista manualmente, utilice `AddPortfolio`, `RemovePortfolio` y `ClearPortfolios`. Establezca `PortfolioFilter` para proporcionar el texto inicial de búsqueda.

En WPF, el [selección de portafolio](xref:StockSharp.Xaml.PortfolioPickerWindow) indica la confirmación con `DialogResult`. Lea `SelectedPortfolio` después de que el usuario confirme la selección.
