# Criar instrumento

Ao clicar no botão **Criar instrumento** ![Designer botão Adicionar 00](../../../images/designer-creation-tool-00.png), abre-se a janela **Edição**. Para criar um instrumento, deve preencher as propriedades do instrumento e clicar no botão **Confirmar**:

![Designer botão Adicionar 01](../../../images/designer-creation-tool-01.png)

Os instrumentos de diferentes fontes têm identificadores unificados. Isto é feito para que o código do robô de negociação não dependa do tipo de ligação ([Conectores](../../api/connectors.md)). É usada a seguinte sintaxe para o identificador do instrumento - **\[código do instrumento\]@\[código da bolsa\]**. Por exemplo, para ações da Apple na bolsa NASDAQ, o identificador será **AAPL@NASDAQ**.

Antes de criar uma carta, abra o diretório de histórico e verifique o identificador completo. Por exemplo, para ações da Sber, é necessário o código `SBER` e a mesma bolsa presente no arquivo local. O mesmo código curto em diferentes bolsas resulta em instrumentos distintos. Após salvar, localize a entrada na janela de seleção de instrumento da estratégia. Verifique o código e a bolsa em colunas separadas.

## Conteúdo recomendado

[Editar instrumento](edit_instrument.md)
