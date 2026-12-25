# Propiedades básicas y avanzadas

En Avalonia, `BasicAdvPropertiesPanel` le permite comenzar con un formulario compacto y abrir todas las propiedades del mismo objeto cuando sea necesario. Cambiar de vista conserva los editores realizados sobre ese objeto.

La captura de pantalla muestra AAPL en modo básico. El formulario incluye el símbolo, el mercado, el tamaño de tick y el paso de volumen. Algunos campos están vacíos. Usted elige independientemente qué campos aparecen en modo básico, sin importar si son requeridos.

![Modo básico de AAPL con paso de precio de 0,01 y de volumen de 1](../../../../images/gui-basic-advanced-properties-basic.png)

Habilite **Configuraciones avanzadas**. Ahora puede encontrar el nombre de la empresa y la moneda, así como expandir el grupo **Identificador externo**. Para volver a la vista compacta, desactive el interruptor.

![Modo avanzado con búsqueda e identificadores de Bloomberg, ISIN y otros sistemas](../../../../images/gui-basic-advanced-properties-advanced.png)

## Elegir los campos del modo básico

Marque con frecuencia las propiedades con el atributo `[BasicSetting]` de `Ecng.ComponentModel`. El panel también reconoce el atributo `[BasicProperty]` de `StockSharp.Xaml.PropertyGrid`. El atributo `[Required]` es responsable del estado obligatorio del campo y no incluye dicho campo en la forma compacta por sí solo.

En este ejemplo, el período de la media móvil es la configuración que más cambian los usuarios. Pueden pasar a modo avanzado cuando necesitan ajustar la precisión.

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:pg="using:StockSharp.Xaml.PropertyGrid"
             x:Class="Guide.SettingsView">
    <pg:BasicAdvPropertiesPanel x:Name="Settings" ShowSearchBox="True" />
</UserControl>
```

```cs
using System.ComponentModel.DataAnnotations;
using Avalonia.Controls;
using Ecng.ComponentModel;

namespace Guide;

public sealed class AverageSettings
{
    [BasicSetting]
    [Display(Name = "Período")]
    public int Period { get; set; } = 20;

    [Display(Name = "Decimales")]
    public int Decimals { get; set; } = 2;
}

public partial class SettingsView : UserControl
{
    public SettingsView()
    {
        InitializeComponent();
        Settings.SelectedObject = new AverageSettings();
    }
}
```

## Cambiar de modo

- Después de establecer `SelectedObject`, verifique `IsBasicModeAvailable`. Si el objeto no tiene propiedades básicas visibles, el panel abre un formulario extendido.
- Establezca `IsAdvancedMode = true` para mostrar todas las propiedades, o `IsBasicMode = true` para volver al formato compacto cuando esté disponible.
- `PlainMaxDepth` establece la profundidad de expansión para las propiedades base anidadas. Cuando el valor es `0`, el panel no las expande en filas separadas.
- `PostImmediately` controla la transmisión del valor introducido al objeto. Los eventos `PropertyValueChanged` y `CellValueChanged` notifican sobre el mismo cambio de propiedad. Suscribirse a uno de ellos para marcar las configuraciones como modificadas. Usar un comando separado de la aplicación para guardar en archivo.

Si se necesitan editores personalizados, fuentes de instrumentos o portafolios, o se requiere validación de valores, consulte la [tabla de propiedades](../object_properties_editing_table.md) y los [editores de valores](../editors.md).
