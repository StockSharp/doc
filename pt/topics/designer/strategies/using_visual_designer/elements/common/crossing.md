# Cruzamento

Coloque a primeira linha em **Para cima**, a segunda em **Abaixo**. O bloco acompanha a mudança de ordem de dois valores comparáveis. Na saída, o evento **Bandeira** aparece apenas em transições.

| Na comparação anterior | Agora | Evento |
|---|---|---|
| Primeiro abaixo do segundo | Primeiro maior ou igual ao segundo | Verdadeiro |
| Primeiro maior ou igual a segundo | Primeiro menor que segundo | Falso |
| Primeiro está abaixo do segundo | Primeiro permanece abaixo | Sem evento |
| O primeiro é maior ou igual ao segundo | O primeiro permanece maior ou igual ao | Sem evento |

Se a primeira linha aproximada de baixo e coincidida com a segunda, a transição para cima já ocorreu. O crescimento adicional não cria um novo evento. Ao se mover de cima, para alcançar a transição para baixo, é necessário cair estritamente abaixo. Para verificar a posição em cada atualização, use [Comparação](comparison.md).

![Duas médias móveis ligadas às entradas do cruzamento](../../../../../../images/designer-crossing-inputs.png)

Veja também [Criar um Elemento Composto](../../composite_elements.md) e [Atraso de Valor](delay_value.md).
