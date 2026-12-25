# Ejecución de estrategias fuera de Designer

Primero, guarde el [diagrama](../export_import/export.md) y registre separadamente las configuraciones del emulador. El archivo describe la estrategia, pero la aplicación receptora aún necesita el instrumento, la historia y las configuraciones de cálculo.

## Verificación en Shell

1. En [Shell](../../shell.md) abra **Emulación**, haga clic en **+** y vaya a la pestaña **Plantillas**.
2. Seleccione **Importar**, especifique `Sma.json`, luego agregue una instancia de la lista. Si el plantilla ya está registrado, utilice la entrada existente.
3. Compruebe los periodos 10 y 80, el volumen 1 y las velas m5. Seleccione `BTCUSDT@BNBFT` y el histórico desde el 1 de marzo hasta el inicio del 4 de marzo de 2024 en UTC.
4. Inicie la emulación. En la prueba de referencia, el incremento mínimo de precio fue de 0,01 y la comisión por ejecución de 0,01. Las 19 ejecuciones sumaron 0,19 de comisión. El resultado pasó de 377,32 a 377,13 tras restar la comisión, con una posición de +1. Utilice los mismos ajustes en Designer para comparar los resultados.

![Plantillas de estrategia de Shell antes de importar](../../../images/designer-shell-import.png)

## Otras opciones

El comando de ejecución a través de [Runner](../../runner.md) requiere su instalación. Para más detalles, consulte [Exportación desde Designer](../../runner/export_from_designer.md). Para una aplicación personalizada que utilice la [API](../../api.md), configure la carga de estrategias, la recuperación de datos y la gestión de ejecuciones directamente dentro de su aplicación.
