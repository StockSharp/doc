# Negociación permitida

![Captura de Negociación permitida](../../../../../../images/designer-tradealloweddiagramelement-00.png)

Este bloque se usa para comprobar si actualmente se permite operar. Se comprueban las siguientes condiciones:

- Todas las suscripciones de la estrategia a datos de mercado deben estar en estado [Online](../../../../../api/market_data/subscriptions.md) (recepción de datos en tiempo real).
- Todos los indicadores deben estar [formados](../../../../../api/indicators.md).
- La estrategia debe funcionar en modo de negociación completo.
- En [modo de negociación](../../../../live_execution/user_interface.md), el tiempo del evento de entrada no debe ser anterior al tiempo de inicio de la estrategia. Se permite un evento con la misma marca de tiempo.

### Conectores de entrada


- **Activador** - señal que determina el momento en que debe realizarse la comprobación.

### Conectores de salida


- **Indicador** - bandera que determina si la sesión de negociación está activa.

## Readyz y cronograma

Conecte **Horario laboral** y **¿Está permitida la negociación?** a entradas diferentes de **Y**. Compare el resultado en las primeras velas mientras se calcula la SMA. Si la comprobación se activa por la vela en sí, podría pasar antes de que la media móvil se actualice. Active una señal desde la salida de la media móvil y repita la prueba. Una respuesta positiva indica que la estrategia está lista en el momento de la comprobación, pero por sí sola no confirma la presentación de órdenes.

![Comprobaciones independientes del horario y de la preparación de la estrategia](../../../../../../images/designer-trading-readiness.png)

## Véase también

[Hora actual](current_time.md)
