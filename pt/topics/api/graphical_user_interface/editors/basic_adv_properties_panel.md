# Propriedades básicas e avançadas

Em Avalonia, o `BasicAdvPropertiesPanel` permite que você comece com uma forma compacta e abra todas as propriedades do mesmo objeto quando necessário. Alternar entre vistas preserva as edições feitas nesse objeto.

A tela de captura mostra a AAPL em modo básico. O formulário inclui o símbolo, a bolsa, o tamanho do tick e o passo de volume. Alguns campos estão vazios. Você escolhe quais campos aparecem no modo básico, independentemente dos que são obrigatórios.

![Modo básico da AAPL com incremento de preço de 0,01 e de volume de 1](../../../../images/gui-basic-advanced-properties-basic.png)

Habilite **Configurações avançadas**. Agora você pode encontrar o nome da empresa e a moeda, bem como expandir o grupo **Identificador externo**. Para retornar à visualização compacta, desative a chave.

![Modo avançado com pesquisa e identificadores de Bloomberg, ISIN e outros sistemas](../../../../images/gui-basic-advanced-properties-advanced.png)

## Escolher os campos do modo básico

Marque as propriedades frequentemente usadas com o atributo `[BasicSetting]` do `Ecng.ComponentModel`. O painel também reconhece o atributo `[BasicProperty]` do `StockSharp.Xaml.PropertyGrid`. O atributo `[Required]` é responsável pelo estado obrigatório do campo e não inclui o campo no formato compacto por si só.

Neste exemplo, o período da média móvel é a configuração que a maioria dos usuários altera. Eles podem alternar para o modo avançado quando precisarem ajustar a precisão.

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

    [Display(Name = "Casas decimais")]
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

## Alternar entre os modos

- Após definir `SelectedObject`, verifique `IsBasicModeAvailable`. Se o objeto não possuir propriedades básicas visíveis, a panel abre um formulário extendido.
- Defina `IsAdvancedMode = true` para exibir todas as propriedades, ou `IsBasicMode = true` para retornar à forma compacta, quando disponível.
- `PlainMaxDepth` define a profundidade de expansão para propriedades base aninhadas. Quando o valor é `0`, o painel não as expande em linhas separadas.
- `PostImmediately` controla a transmissão do valor inserido para o objeto. Os eventos `PropertyValueChanged` e `CellValueChanged` notificam sobre a mesma mudança de propriedade. Inscreva-se em um deles para marcar as configurações como modificadas. Use um comando separado da aplicação para salvar no arquivo.

Se forem necessários editores personalizados, fontes de instrumentos ou portfólios, ou se for necessário validação de valores, consulte a [tabela de propriedades](../object_properties_editing_table.md) e os [editores de valores](../editors.md).
