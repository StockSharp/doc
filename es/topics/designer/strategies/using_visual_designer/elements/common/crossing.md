# Cruce

Coloque la primera línea en **Arriba**, la segunda en **Abajo**. El bloque sigue el cambio de orden entre dos valores comparables. En la salida, el evento **Bandera** aparece únicamente en caso de transición.

| En la comparación anterior | Ahora | Evento |
|---|---|---|
| Primero bajo segundo | Primero mayor o igual que segundo | Verdadero |
| Primero mayor o igual que segundo | Primero menor que segundo | Falso |
| Primero está por debajo de segundo | Primero permanece por debajo | Sin evento |
| El primero es mayor o igual que el segundo | El primero permanece mayor o igual que | Sin evento |

Si la primera línea se acerca desde abajo y coincide con la segunda, ya se ha producido la transición hacia arriba. El crecimiento adicional no genera un nuevo evento. Al moverse desde arriba, para lograr una transición hacia abajo, es necesario caer estrictamente por debajo. Para verificar la posición en cada actualización, utilice [Comparación](comparison.md).

![Dos medias móviles conectadas a las entradas del cruce](../../../../../../images/designer-crossing-inputs.png)

Véase también [Creación de un Elemento Compuesto](../../composite_elements.md) y [Retardo de Valor](delay_value.md).
