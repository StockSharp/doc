# Seletor de instrumentos

Adicione `SecurityPicker` se o usuário precisar encontrar um instrumento por código e selecionar uma ou mais linhas. Em Avalonia, este componente combina uma barra de busca, filtros e [a tabela de instrumentos](table.md).

![Busca acima da lista de ações com preços do último negócio, de compra e de venda](../../../../images/gui-security-picker.png)

A tela de captura mostra **Todos** no filtro de tipo. Digite `AAPL` e verifique a bolsa nos resultados. Instrumentos em diferentes bolsas podem compartilhar um símbolo. Para filtrar por bolsa, ative `ShowBoardFilter` e defina `BoardFilter`.

## Selecionar uma única linha

Em modo `None`, a seleção múltipla está desabilitada. O usuário pode selecionar apenas um instrumento. O parâmetro `ShowCommonStatColumns` também exibe as colunas referentes à última negociação e às melhores ofertas.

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

Passe a lista pronta com uma única chamada `SetSecurities`. Quando o usuário seleciona uma linha, o manipulador `SecuritySelected` exibe o identificador abaixo da tabela. Quando a seleção é removida, ele limpa a etiqueta.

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

Chame `Dispose` quando fechar a vista permanentemente. Leia `Picker.SelectedSecurity` para obter a seleção atual. Atribuir a propriedade no código pode ignorar o manipulador das seleções do usuário.

## Pesquisar e atualizar a lista

- `SearchText` define a consulta de busca e `SecurityTypeFilter` define o tipo de instrumento. `FilteredSecurities` contém as linhas que correspondem aos dois filtros.
- Para selecionar múltiplas linhas, defina `SelectionMode="Row"` e leia `SelectedSecurities`. A seleção de múltiplas células está disponível no modo `Cell`.
- `AddSecurity` e `RemoveSecurity` modificam a lista local de instrumentos um a um. Para excluir instrumentos específicos dos resultados, use `ExcludeSecurities`.
- Se o aplicativo gerencia os dados de referência, você pode atribuir um `SecurityProvider`. As cotações do mercado são geridas por um `MarketDataProvider` separado. Para exibir dados que já foram recebidos pelo aplicativo, use `ProcessLevel1`.
- `ShowCommonOptionColumns` abre os campos de opção, incluindo strike e volatilidade. Para acessar a tabela aninhada, use `UnderlyingGrid`.

Para WPF, um exemplo de carregamento de instrumentos no [SecurityPicker](xref:StockSharp.Xaml.SecurityPicker) está localizado em `Samples/01_Basic/01_ConnectAndDownloadInstruments`.
