# Velas

Para importar velas, selecione o item **Importar \=\> Velas** no menu principal da aplicação.

![Hydra importação de velas](../../../images/hydra-import-candles.png)

## Processo de importação de velas

1. **Configurações de Importação**.

   Na linha superior do painel escolhem-se o tipo de dados, **Unidade** - o armazenamento onde os dados serão guardados no formato [S#](../../api.md), o **Formato** de armazenamento e o **Arquivo** a importar (pode ser escolhido com o botão **Procurar**). Por baixo define-se como ler o ficheiro.

   **Comum**
   - **Diretório de dados** - pasta com os ficheiros, se não for importado um único ficheiro, mas todos os ficheiros adequados da pasta.
   - **Máscara de ficheiro** - máscara de ficheiro usada ao analisar o diretório. Por exemplo, vela \_\*.csv.
   - **Subdiretórios** - procurar ficheiros também nas pastas aninhadas.
   - **Separador de colunas** - separador de colunas. A tabulação é indicada por TAB.
   - **Linha** - fim de linha no ficheiro: CR LF, LF ou CR.
   - **Pular linhas** - número de linhas desde o início do ficheiro a ignorar (se contiverem metainformação).
   - **Intervalo** - frequência de atualização dos dados.

   **Instrumentos**
   - **Informação alargada** - guardar os campos importados adicionais no armazenamento de informação adicional
   - **Duplicados** - indica se os instrumentos duplicados serão atualizados caso já existam.
   - **Ignorar instrumentos sem ID** - ignorar os instrumentos sem identificador.
2. Configure os parâmetros de importação para os campos [S#](../../api.md).
   - **campo S#** - valor do campo S# (**Instrumento**, **Mercado**, etc.).
   - **Associações** - corresponder o valor da coluna no ficheiro ao tipo StockSharp (se necessário).
   - **Formato** - formato dos dados. Normalmente usado ao importar valores de data e hora (consulte [importação de transações](ticks.md)).
   - **Usar** - indica se os dados devem ser usados durante a importação.
   - **Ordem dos campos** - sequência em que estão dispostas as colunas de propriedades do item importado.

     Por exemplo, se o ficheiro importado tiver o seguinte modelo:

     ```none
     {SecurityId.SecurityCode},{SecurityId.BoardCode},{OpenTime:yyyyMMdd},{OpenTime:default:HH:mm:ss},{OpenPrice},{HighPrice},{LowPrice},{ClosePrice},{TotalVolume}

     ```

     Então a seguinte definição corresponderá a esse modelo:![Hydra propriedades de importação de velas](../../../images/hydra-import-prop-candles.png)

     Aqui:

     O valor **Instrumento** corresponde a **{SecurityId.SecurityCode}** com o número de sequência **0**.

     > [!TIP]
     > Em programação, o número ordinal do primeiro elemento é sempre 0

     O valor **Mercado** corresponde a **{SecurityId.BoardCode}** com o número de sequência **1**. E assim sucessivamente.
   - **Por predefinição** - valor predefinido do campo. Por exemplo, pode ser usado para valores de campo repetidos (**Instrumento** ou **Mercado** ao importar transações, livros de ordens, etc.; consulte [importação de transações](ticks.md)), se a informação correspondente não estiver no ficheiro de dados.
   - **Zero** - em alguns casos, ao guardar dados, algumas propriedades podem ser guardadas como "0", o que é um erro. Por exemplo, o valor do preço, por vários motivos, pode ser igual a 0, o que não é aceitável e, no futuro, levará a uma leitura incorreta. Isto pode causar o funcionamento incorreto das estratégias que trabalham com esses dados e, consequentemente, um resultado errado. Ao assinalar a caixa, o utilizador especifica que os dados nesta secção, se forem iguais a 0, são escritos como vazios, ou seja, como ausentes. Durante o trabalho posterior, por exemplo em testes, o utilizador verá um erro de ausência de dados, que indicará uma importação incorreta. Na prática, isto protege o utilizador contra dados "danificados", permitindo um trabalho mais correto.

   O utilizador pode configurar um grande número de propriedades para os dados transferidos. Com base no modelo do ficheiro importado, é necessário especificar a propriedade e atribuir-lhe o número necessário na sequência.
3. Para pré-visualizar os dados, clique no botão **Pré-visualizar**.![Hydra pré-visualização da importação de velas](../../../images/hydra-import-preview-candles.png)
4. Clique no botão **Importar**.

## Verifique duas linhas

Esclareça a hora em que o provedor registra. Para essa verificação, é necessário o horário de abertura. Se o arquivo conter o horário de fechamento de um intervalo de cinco minutos, primeiramente converta-o para o início desse intervalo. Defina a zona horária original.

![Prévia de duas linhas de velas antes da importação](../../../images/hydra-csv-bars-preview.png)

Após a importação, abra as [velas do disco](../working_with_data/view_and_export/candles.md) sem construir a partir de outro tipo de dados. No arquivo do tutorial, as linhas começam às 12:00 e 12:05 UTC. Quando exibidas na hora de Moscou, espera-se 15:00 e 15:05. Verifique a ordem dos valores máximo e mínimo, bem como a parte fracionária do volume.
