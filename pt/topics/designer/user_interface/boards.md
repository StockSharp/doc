# Mercados de negociação

No painel **Editor de mercados**, pode criar **Mercados** e **Bolsas**, e ver ou personalizar os existentes.

![Captura de ecrã de Mercados de negociação](../../../images/designer-boards.png)

Em [S#](../../api.md), os instrumentos de diferentes origens utilizam um identificador unificado composto pelo código do instrumento e pelo código do mercado. A sintaxe é [**código do instrumento**]@[código do mercado]. Por exemplo, para as ações **AAPL** da bolsa **NASDAQ**, o identificador é **AAPL@NASDAQ**. Cada instrumento está associado a um mercado específico no qual é negociado. No entanto, o instrumento pode ser negociado em diferentes mercados. Neste caso, os códigos dos mercados serão diferentes. Para cada mercado, pode configurar um horário de trabalho com dias úteis e fins-de-semana.

A bolsa pode ter vários mercados com diferentes condições de negociação (hora da sessão, comissão, etc.). Mas cada mercado está associado a uma bolsa específica. Portanto, no **Editor de mercados**, quando seleciona um mercado, a informação sobre a bolsa será automaticamente alterada para a bolsa onde o mercado se encontra. Para cada bolsa, pode definir o código da bolsa, o país e os nomes em russo e em inglês.

## Um dia regular, uma exceção e o último dia do período

No local de treinamento, ative o horário e especifique a zona horária. Para o período até e incluindo 31 de dezembro, defina as horas gerais e as horas específicas para segunda-feira. Marque 25 de dezembro como dia não comercial e defina uma sessão em 31 de dezembro das 10:00:00 às 13:59:59.

Salve a bolsa e abra novamente. Em 25 de dezembro, os intervalos deveriam estar ausentes. Em 31 de dezembro, verifique dois momentos adjacentes. A sessão ainda está em andamento às 13:59:59 e já terminou às 14:00:00. Verifique a hora no fuso horário da bolsa.

![Horário com um intervalo próprio para segunda-feira](../../../images/designer-session-calendar.png)
