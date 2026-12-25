# Tabela de edição de propriedades de objetos

O `PropertyGridEx` no Avalonia cria uma tabela com base nas propriedades do objeto passado para `SelectedObject`. A esquerda estão os nomes das propriedades e à direita estão os editores de valor. O tipo de editor depende do tipo da propriedade. Por exemplo, para uma bolsa é possível selecionar um valor numa lista, e para um tick de preço é possível inserir um número.

![Tabela avançada de propriedades da AAPL com pesquisa e os grupos Geral e Derivativos](../../../images/gui-property-data-grid.png)

Na imagem, o modo extendido está aberto. Clique em **Configurações Básicas** para manter os campos frequentemente usados. O link acima da tabela indica o modo para o qual você pode alternar. Expanda **Identificador externo** para visualizar os códigos de instrumento em diferentes sistemas.

## Exibir as propriedades de um instrumento

Adicione uma tabela ao markup da vista. No exemplo, a busca e a descrição da propriedade selecionada são incluídas explicitamente.

```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:pg="using:StockSharp.Xaml.PropertyGrid"
             x:Class="Guide.InstrumentProperties">
    <pg:PropertyGridEx x:Name="Properties" ShowSearchBox="True"
                       ShowDescription="True" IsCategorized="True" />
</UserControl>
```

Passe o instrumento da lista de referência da aplicação. Para visualizar o layout como mostrado na tela de captura, alterne para o modo avançado **após** atribuir o objeto. Ao alternar entre objetos, a tabela reavalia se o objeto possui propriedades básicas.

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

`IsModified` no exemplo acompanha as modificações. A tabela edita diretamente a instância passada. Se um diálogo exigir um botão **Cancelar**, passe à tabela uma cópia de trabalho e transfira as alterações de volta ao objeto original apenas após confirmação.

## Escolher campos e editores

- `UseBasicSettings` seleciona o modo de acordo com os atributos. Defina `false` para exibir sempre todos os campos. O [exemplo com dois modos](editors/basic_adv_properties_panel.md) mostra como marcar as propriedades básicas.
- `HiddenProperties` exclui as propriedades especificadas, `IsReadOnly` impede a edição. `SearchText` define a string de busca programaticamente.
- `SecurityProvider`, `ExchangeInfoProvider` e `PortfolioProvider` definem fontes de instrumentos, dados de referência de bolsa e portfólios. Para um conjunto pronto de portfólios, você pode usar `Portfolios`.
- Os editores integrados trabalham com [instrumentos](xref:StockSharp.BusinessEntities.Security), [portfólios](xref:StockSharp.BusinessEntities.Portfolio), [bolsas](xref:StockSharp.BusinessEntities.ExchangeBoard), [unidades de medida](xref:StockSharp.Messages.Unit), enumerações, datas e intervalos de tempo. Editores personalizados podem ser conectados via `EditorProviders`.
- Para verificação adicional, defina um `ValueValidator`. Inscreva-se em `ValidationChanged` se a disponibilidade do comando depender de `HasValidationErrors`.

Um exemplo de uso do [PropertyGridEx](xref:StockSharp.Xaml.PropertyGrid.PropertyGridEx) em uma janela WPF está localizado em `Samples/06_Strategies/10_LiveTerminal/StrategyEditWindow.xaml`.
