# Gestión de riesgos

En el panel **Riesgo**, puede establecer la configuración de control de riesgos. El panel se abre con la opción **Vista → Riesgos** del [menú principal](ribbon.md).

Para añadir una **Regla de riesgo**, hay que seleccionar su tipo en la lista situada debajo de la tabla y pulsar el botón **Añadir regla**. La regla aparecerá en la tabla y, a la derecha, su configuración: la condición de activación de la **Regla de riesgo** y la acción (Cerrar posiciones, Detener negociación, Cancelar órdenes) que se ejecutará cuando se cumpla la condición. Debajo de la configuración se muestra la descripción de la regla seleccionada. El botón **Eliminar regla** elimina las reglas seleccionadas.

![Terminal Regla de riesgo](../../../images/terminal-risk-rule.png)

Las reglas las comprueba la conexión de Terminal, sobre las órdenes, las operaciones y los datos de cartera que pasan por ella. El conjunto de reglas se guarda entre inicios del programa.

La lista de reglas de riesgo y su descripción está disponible en la sección [Gestión de riesgos](../../designer/user_interface/risk_management.md).

## Prueba el umbral de un límite de volumen

Seleccione **Volumen de la orden**, establezca un valor de 2 y elija la acción **Detener la negociación**. Para la reproducción, use un emulador aislado. En la prueba de control, se colocó un receptor local detrás del adaptador de riesgo. Las órdenes no fueron enviadas al mercado.

![Volumen de dos unidades y acción para detener la operativa](../../../images/terminal-risk-order-volume.png)

| Solicitud | Volumen | Lo que ocurrió en el ensayo histórico |
| ---: | ---: | --- |
| 1 | 1,99 | La orden pasó la verificación |
| 2 | 2,00 | La regla fue activada y el adaptador rechazó esta orden |
| 3 | 2,01 | La orden fue rechazada mientras el bloque estaba activo |
| 4 | 1,99 | La regla elevó el bloque y la orden pasó la verificación |
| 5 | 2,01 | La regla se activó nuevamente y el adaptador rechazó la orden |

**El límite está incluido en la condición.** En este ejemplo solo llegaron al receptor las solicitudes 1 y 4. Con un límite de 2, el adaptador rechaza tanto las órdenes nuevas como las modificaciones cuyo volumen indicado sea de dos unidades o más. Se pueden seguir cancelando órdenes. Un límite de cero desactiva la regla.

El bloque se eleva en la próxima orden válida, si la operación no está restringida por otra regla. Para verificar su compilación, compárese los mensajes en el [registro](logs.md) con las respuestas por número de solicitud. En versiones anteriores, la primera orden que provocó una parada podría haber pasado. Revise tanto el primer disparo en la solicitud 2 como el re-disparo en la solicitud 5.
