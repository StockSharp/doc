# Bandera

![Designer bandera](../../../../../../images/designer-flag-00.png)

El componente "Flag" se usa para gestionar una bandera binaria, que puede establecerse o restablecerse según señales entrantes.

## Conectores de entrada

- **Activador**: acepta cualquier valor excepto `False`. Establece la bandera al recibir el primer valor adecuado. Si la bandera ya está establecida, las señales posteriores se ignoran hasta que se restablezca.
- **Restablecer**: acepta cualquier valor excepto `False`. Restablece la bandera, permitiéndole responder a activaciones posteriores.

## Conectores de salida

- **Señal**: emite una señal cuando la bandera está establecida.

## Cómo permitir una entrada por sesión

Después de la primera impulso, la bandera mantiene su estado. Para la próxima sesión, conecte una rama separada de reinicio. Establezca el intervalo de reinicio en [Horario de negociación](../time/working_time.md). Envíe el resultado directamente a **Reiniciar**, y a través de la negación lógica a **Disparador**. Durante el intervalo de reinicio, el reinicio está permitido y la iniciación está bloqueada.

Revise el bloque sin velas. Si la fuente no proporcionó un evento durante el reinicio, el comienzo de un nuevo día no modificará el estado. Seleccione el intervalo que contiene eventos de entrada y compara el número de desencadenantes.

![Rama del horario de sesión para restablecer la marca](../../../../../../images/designer-session-flag.png)
