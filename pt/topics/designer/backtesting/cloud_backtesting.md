# Testes na nuvem

## Antes de enviar um trabalho na nuvem

Execute um teste histórico curto localmente primeiro. Ative a execução na nuvem. O caminho local e o formato de armazenamento já não determinam a fonte de dados. Faça login, insira pelo menos três caracteres, como `SBER`, no catálogo da nuvem e verifique a bolsa. Um instrumento no seu banco de dados local pode não ter dados na nuvem.

Se o programa pedir que entre na conta ou confirme o instrumento, o cálculo ainda não foi enviado. Antes de confirmar, verifique as datas, os parâmetros e as condições do serviço. Consulte o estado da tarefa aceita na aba **Nuvem**.

![Opção de teste histórico na nuvem na faixa de opções](../../../images/designer-cloud-toggle.png)

Para testar estratégias na nuvem, é necessário encontrar primeiro todos os instrumentos de interesse. Para isso, no **Designer**, abra o painel de pesquisa de instrumentos disponíveis para teste no separador **Nuvem**:

![Testes na nuvem 01](../../../images/designer-backtest-cloud-01.png)

Quando introduz o nome do instrumento no campo de pesquisa e clica em **Pesquisar** (ou prime **tecla Enter**), o servidor StockSharp devolve resultados de pesquisa adequados. Os intervalos de datas dos dados históricos também serão indicados à direita dos nomes dos instrumentos.

Este procedimento só precisa de ser feito uma vez para cada novo instrumento. Depois disso, os instrumentos encontrados serão guardados localmente no disco e, ao reiniciar o **Designer**, já serão carregados a partir do armazenamento local. Este passo é necessário porque a especificação do instrumento é obrigatória ao iniciar a estratégia (bem como ao especificar instrumentos diretamente no bloco [Variável](../strategies/using_visual_designer/elements/data_sources/variable.md)).

Depois, deve voltar à estratégia e ativar a opção de nuvem no separador **Teste histórico**:

![Testes na nuvem 00](../../../images/designer-backtest-cloud-00.png)

Ao iniciar o teste, a estratégia será enviada para a nuvem StockSharp em vez de ser testada localmente:

![Testes na nuvem 02](../../../images/designer-backtest-cloud-02.png)

Após a conclusão do teste, o relatório com os resultados será apresentado no separador de espera de tarefas:

![Testes na nuvem 03](../../../images/designer-backtest-cloud-03.png)

Se quiser ver o histórico dos testes na nuvem, bem como as tarefas ativas atuais, abra o painel **Tarefas** no separador **Nuvem**:

![Testes na nuvem 04](../../../images/designer-backtest-cloud-04.png)
