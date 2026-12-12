# Instalar y eliminar aplicaciones

En la pestaña **Aplicaciones** de [Installer](../installer.md) puede instalar una aplicación junto con sus conectores. El ejemplo de [Hydra](../hydra.md) muestra cómo elegirlos durante la instalación y cambiar la selección más adelante.

## Catálogo

En **Instalado** aparecen las aplicaciones de este equipo y sus versiones. Busque Hydra en **Disponible**. Al pasar el puntero por un conector del catálogo, verá el enlace **¿Cómo instalar?**

![Catálogo de aplicaciones con el enlace a la guía de instalación de Binance](../../images/installer-select-app.png)

Abra el menú junto al embudo de **Disponible**. Los cambios de categoría se aplican de inmediato. **Todo** selecciona todas las categorías y **Limpiar** las desmarca. El filtro de categorías mantiene visibles las aplicaciones instaladas.

![Selección de categorías para los productos disponibles](../../images/installer-category-filter.png)

## Contrato de licencia

Si al iniciar sesión aparece el contrato de licencia en la parte inferior de la ventana, léalo y marque la casilla para aceptarlo. Solo tiene que hacerlo una vez.

## Qué hacer con el producto

Pase el puntero por Hydra y pulse la flecha hacia abajo de **Instalar**. Puede marcar acciones para varias aplicaciones. Si vuelve a pulsar el mismo botón, se anula la selección. Pulse **Continuar**.

![Hydra marcada para su instalación](../../images/installer-download.png)

## Asistente

**1. Revise las opciones.** En **Parámetros de instalación**, elija una carpeta vacía para la nueva instalación, compruebe la versión y decida si desea crear un acceso directo.

**2. Elija los conectores.** Si hay complementos disponibles para la aplicación, todos aparecen marcados en **Complementos**. Desmarque los que no necesite o use la casilla junto al nombre de un grupo para cambiar todo el grupo. Si cambia la selección de FIX en un grupo, cambiará en todos los demás.

![Binance, OKX, Plaza y FIX seleccionados para Hydra](../../images/installer-installation-directory.png)

**3. Compruebe la lista.** Pulse **Siguiente**. En este ejemplo aparecen Binance, OKX, Plaza y FIX con sus versiones. FIX figura una sola vez. Pulse **Regresar** para modificar la selección o **Ejecutar** para iniciar la instalación.

![Carpeta, versión de Hydra y cuatro conectores antes de la instalación](../../images/installer-installation-summary.png)

**4. Compruebe el resultado.** Si pulsa **Regresar** o **Cerrar** durante la instalación, el asistente le pedirá que confirme la cancelación. Una marca verde y la lista de componentes instalados indican que la operación terminó correctamente. Pulse **Cerrar** para volver al catálogo. Si se produce un error, consulte los [registros](logs.md).

![Instalación correcta de Hydra y los conectores elegidos](../../images/installer-installation-complete.png)

### Añadir o quitar un conector más adelante

En **Instalado**, elija **Reparar** en la fila de la aplicación y pulse **Continuar**.

![Botón de reparación de una aplicación instalada](../../images/installer-repair-app.png)

Para cambiar solo los complementos, desmarque la casilla superior de reparación de la aplicación principal. Seleccione los conectores nuevos y deje marcados los que desee conservar. **Si desmarca un conector instalado, se eliminará.** El ejemplo añade Bithumb a los cuatro anteriores. Pulse **Siguiente**, compruebe la lista y pulse **Ejecutar**.

![Incorporación de Bithumb sin reinstalar Hydra](../../images/installer-change-connectors.png)

### Desinstalar una aplicación

Pulse **Eliminar** y después **Continuar**. Si el asistente permite eliminar la carpeta de datos, deje la casilla sin marcar para conservar los ajustes y los datos descargados. Compruebe la lista y pulse **Ejecutar**.

![Botón para eliminar la aplicación instalada](../../images/installer-remove-app.png)

**Ver [tutorial en video](videos/install_and_remove_apps.md)**

## Contenido recomendado

[Actualizar aplicaciones](update_apps.md)

[Registros](logs.md)
