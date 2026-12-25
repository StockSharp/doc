# Importação

[Hydra](../hydra.md) permite importar os seus próprios dados guardados no formato .csv. Para importar, abra o menu **Importar** e selecione o tipo de dados de bolsa que pretende importar.

![Captura de ecrã de Importação](../../images/hydra-import-menu.png)

Podem ser importados os seguintes tipos:

- [Velas](importing/candles.md)
- [Instrumentos](importing/instruments.md)
- [Ticks](importing/ticks.md)
- [Livros de ordens](importing/order_books.md)
- [Registo de ordens](importing/order_log.md)
- [Level 1](importing/level_1.md)
- [Notícias](importing/news.md)
- [Transações](importing/transactions.md)

**Ver [tutorial em vídeo](videos/import_task.md)**

## O que verificar antes da importação

Abra o arquivo de origem como texto. Se uma linha conter quatro delimitadores de campo, espera-se cinco colunas. No arquivo de tutorial, os campos são separados por ponto-e-vírgula, e a parte fracionária de um número é separada por ponto. Essas são configurações diferentes.

![Separador, cabeçalho ignorado e dois primeiros campos do ativo](../../images/hydra-csv-map.png)

Para um arquivo com um cabeçalho e duas registros, pule a primeira linha. Confira os campos na ordem do arquivo e clique em **Pré-visualização**. A tabela deverá conter duas linhas. Caso haja três linhas, verifique se os cabeçalhos foram incluídos na referência. A ausência de erros de parsing não garante que os campos estejam corretamente alinhados.
