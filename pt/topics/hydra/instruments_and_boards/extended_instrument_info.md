# Informações alargadas do instrumento

Ao arrancar, o [Hydra](../../hydra.md) lê automaticamente informações adicionais sobre os instrumentos a partir dos ficheiros **CSV** em `StockSharp/HydraAvalonia/Extended info`, na pasta Documentos do utilizador. A edição WPF usa `StockSharp/Hydra/Extended info` na mesma pasta.

As informações alargadas podem incluir quaisquer detalhes adicionais sobre um instrumento (por exemplo, país, cidade, mercado, etc.).

Cada fonte de informações alargadas (ficheiro CSV) contém uma lista de instrumentos e as propriedades disponíveis. Para cada fonte, as informações alargadas são únicas.

Se a fonte não contiver informações alargadas para um instrumento, as colunas correspondentes na lista de instrumentos ficarão vazias.

Para selecionar as informações alargadas necessárias, deve:

1. No painel **Instrumentos**, clique no botão **Informação alargada**![Captura de ecrã de Informações alargadas do instrumento 1](../../../images/hydra-extended-instrument-info-securities.png)
2. Aparecerá uma janela na qual deve selecionar o caminho para o ficheiro CSV necessário![Captura de ecrã de Informações alargadas do instrumento 2](../../../images/hydra-extended-instrument-info-window.png)

Abaixo está um exemplo de um ficheiro **CSV** de informações alargadas. Os valores são separados por ponto e vírgula: a primeira linha contém os nomes das propriedades, a segunda, os seus tipos, e cada uma das seguintes, o identificador do instrumento e os valores das suas propriedades:

```
SecurityId;Country;City;Site
string;string;string;string
SBER@TQBR;Rússia;Moscovo;www.sberbank.ru
GAZP@TQBR;Rússia;São Petersburgo;www.gazprom.ru
```
