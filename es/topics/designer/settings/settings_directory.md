# Recuperación de perfil y datos manuales

## ¿Dónde se almacenan los archivos?

La versión Avalonia almacena típicamente el perfil en **Documentos → StockSharp → DesignerAvalonia**. La versión WPF utiliza **Documentos → StockSharp → Designer**. Si los directorios de Avalonia no existen, el programa puede migrar los datos del perfil existente de WPF al iniciar. El programa y el perfil se encuentran en directorios diferentes. Para [actualización](../update_to_the_new_version.md), use el Instalador.

| Archivo o carpeta | Propósito |
|---|---|
| `Backtest`, `Live`, `Remote`, `Optimization` | Configuraciones para pruebas históricas, negociación en tiempo real, ejecuciones remotas y optimización |
| `Custom`, `Indicator` | Elementos e indicadores personalizados |
| `settings.json` | Diseño, configuraciones de la aplicación y conexiones |
| `platform_config.json`, `logManager.json` | Configuración de la plataforma y registros de eventos |
| `Logs` | Archivos de registro cuando se escriben en este directorio |
| `exchange.csv`, `exchangeboard.csv`, `security.csv` | Mercados, centros de negociación y instrumentos |
| `portfolio.csv`, `position.csv` | Datos de portafolio y posición cuando se utilizan estos archivos |
| `Storage` | Historial local, si este es el directorio seleccionado de almacenamiento |

## Restaurar una configuración

Para corregir la etiqueta, basta con editar la [descripción en la tabla](../user_interface/schemas.md). Si la tarjeta en sí está dañada, se requerirá una copia guardada de ella.

1. Cálculos de parada, desconexión del comercio y cierre del Diseñador. Guarde el perfil actual completo en un lugar seguro. Si la historia se almacena de forma separada, anote su ruta.
2. Compare el archivo en `Backtest` con su copia de seguridad. Verifique el `Id` externo, la `Description` y el nombre del diagrama. El identificador de la composición anidada y el identificador de configuración tienen fines diferentes.
3. Compruebe las diferencias. Al reemplazar el archivo completo, los parámetros anteriores, las conexiones y el código fuente se restaurarán. Si son necesarios en su forma actual, guarde ambas versiones por separado.
4. Restaurar solo el archivo requerido bajo su nombre original. Una vez iniciado, verifique el nombre y propiedades de la estrategia, las líneas adyacentes y la disponibilidad de su historial.

![Nombre del esquema e identificador de la composición en el archivo de configuración](../../../images/designer-configuration-identity.png)

En la versión de prueba, la descripción especificaba un volumen de 25, mientras que el valor real de la variable era 1. Después de restaurar una tarjeta desde un archivo de archivo, ambos valores coincidieron. Las configuraciones del espacio de trabajo no se reemplazaron durante este proceso. Para pasar una estrategia a otra persona, use [exportación](../export_import/export.md). No comparta el perfil con datos de conexión.
