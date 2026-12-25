# Otimização de portefólio

O [Designer](../../designer.md) permite testar uma estratégia em vários instrumentos em simultâneo. Para isso, clique no botão [Otimização](brute_force.md).

![Designer Teste de carteira](../../../images/designer-portfolio-testing.png)

Nos parâmetros de otimização, defina o parâmetro **Instrumento** e selecione na lista os instrumentos para os quais pretende executar o teste. No **Friso**, defina o período de teste e o armazenamento de dados de mercado. Depois de clicar no botão **Iniciar**, o teste será iniciado em todos os instrumentos em simultâneo.

Mantenha premida a tecla **Ctrl** ao clicar nas linhas da janela de seleção para incluir vários instrumentos.

## Uma configuração para dois instrumentos

Selecione ambos os instrumentos na lista enquanto mantém **Ctrl**. Para uma média móvel rápida, coloque ambos os limites em 15. Para uma lenta, defina-os em 30. Certifique-se de que são esperadas duas execuções e que ambas utilizam os valores especificados.

Para 1 de abril de 2025, no histórico de exemplo, foram registrados ganhos de 0,36 e uma posição de +1 para `SBER@MICEX`, e perdas de −0,31 com posição nula para `GAZP@TQBR`. Abra negociações separadas para o Gazprom e verifique duas perdas de 0,19 e 0,12. Os resultados individuais de execução não simulam a divisão de um único saldo entre instrumentos.

![Linhas de resultado separadas para SBER e GAZP](../../../images/designer-multi-security.png)
