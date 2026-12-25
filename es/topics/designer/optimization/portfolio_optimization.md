# Optimización de cartera

[Designer](../../designer.md) permite probar una estrategia en varios instrumentos al mismo tiempo. Para ello, haga clic en el botón [Optimización](brute_force.md).

![Designer Prueba de cartera](../../../images/designer-portfolio-testing.png)

En los parámetros de optimización, establezca el parámetro **Instrumento** y seleccione en la lista los instrumentos para los que desea realizar la prueba. En la **Cinta**, establezca el período de prueba y el almacenamiento de datos de mercado. Después de hacer clic en el botón **Iniciar**, la prueba comenzará en todos los instrumentos simultáneamente.

Mantenga pulsada la tecla **Ctrl** al hacer clic en las filas del selector para incluir varios instrumentos.

## Una configuración para dos instrumentos

Seleccione ambos instrumentos en la lista manteniendo presionado **Ctrl**. Para una media móvil rápida, coloque ambos límites en 15. Para una lenta, establezca ellos en 30. Asegúrese de que se esperen dos lanzamientos y que ambos utilicen los valores especificados.

Para el 1 de abril de 2025, en la historia de ejemplo, se registraron ganancias de 0,36 y una posición de +1 para `SBER@MICEX`, y pérdidas de −0,31 con una posición nula para `GAZP@TQBR`. Abra operaciones separadas para Gazprom y verifique dos pérdidas de 0,19 y 0,12. Los resultados individuales de la ejecución no simulan la división de un saldo único entre instrumentos.

![Filas de resultados separadas para SBER y GAZP](../../../images/designer-multi-security.png)
