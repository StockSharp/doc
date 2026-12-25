# Recuperación

Puede restaurar los datos desde el almacenamiento de dos formas:

- Descargar los objetos almacenados desde la consola de AWS. Para ello, haga clic derecho sobre el objeto y seleccione **Descargar** en el menú contextual.![Descarga de Aws3](../../../../images/amazon-s3-download-backup.png)

  > [!TIP]
  > Este método permite descargar solo un objeto (archivo) a la vez.
- Usar la aplicación gratuita [S3 Browser](https://s3browser.com/) para descargar los datos.

## Compruebe en un directorio separado

1. Restaurar archivos en una carpeta vacía mientras se preserva la estructura de directorios. Comparar tamaños y sumas de control con la copia.
2. Espesifique este directorio como un disco separado. Si no hay perfil de instrumento en el nuevo perfil, ejecute [sincronización](../synchronization.md).
3. En el panel de velas, seleccione la ubicación de los datos restaurados, el formato de los datos y el intervalo de las velas. Compruebe ambas fechas. Ordene las horas de forma ascendente y descendente y compare la primera y la última vela con las originales.

Dos días completos de velas de cinco minutos sin interrupciones deben contener 576 horas de apertura distintas. Compare los límites en la misma zona horaria. Al terminar, vuelva a seleccionar la unidad habitual.
