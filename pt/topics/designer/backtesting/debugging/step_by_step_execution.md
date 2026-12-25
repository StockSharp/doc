# Execução passo a passo

Para iniciar a execução passo a passo, coloque um ponto de interrupção no elemento onde a execução deve parar primeiro. Depois de o [Designer](../../../designer.md) parar nesse elemento, clique no botão ![Designer controlo de depuração 03](../../../../images/designer-debug-03.png)**Próximo elemento**. O Designer passará de um elemento para o seguinte e mostrará como a estratégia é executada passo a passo.

Para entrar num **elemento composto**, aguarde até que a execução passo a passo chegue a ele e clique em ![Designer controlo de depuração 04](../../../../images/designer-debug-04.png)**Entrar**. O passo seguinte será executado dentro do **elemento composto**. Para sair do **elemento composto**, clique em ![Designer controlo de depuração 05](../../../../images/designer-debug-05.png)**Sair**.

## Verifique como os ramos do diagrama se dividem

Defina um ponto de interrupção na saída da fonte de vela conectada às duas SMAs. Quando a execução é pausada, verifique qual bloco está destacado. Faça um passo e observe a execução mover-se para o indicador.

![Um passo da saída de velas para a SMA 10](../../../../images/designer-step-to-indicator.png)

Continue os passos até ver o segundo ramo executado. Receber uma vela não significa necessariamente que o indicador está pronto. Por exemplo, uma SMA 80 precisa de 80 valores para uma janela completa.

## Verifique a ordem de avaliação

Em um ponto de interrupção, anote ambos os preços e o resultado da comparação. Avance um passo e verifique qual entrada recebeu o resultado. Na próxima vez que atingir o ponto de interrupção, compare o timestamp da vela com o anterior. Vários passos podem processar a mesma vela.

## Conteúdo recomendado

[Otimização](../../optimization/brute_force.md)
