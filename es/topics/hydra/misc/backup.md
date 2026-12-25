# Copia de seguridad

[S#](../../api.md) proporciona funcionalidad para realizar copias de seguridad de los datos descargados en el almacenamiento en la nube [Amazon Web Services (AWS)](https://aws.amazon.com/s3/).

Para crear copias de seguridad, es necesario crear y configurar una cuenta en AWS y después crear y configurar la "tarea de copia de seguridad".

## Qué incluir en una copia de seguridad

Aclarar qué necesita ser restaurado. Para transferir dos días de datos de velas, preservar la estructura de directorios desde la carpeta raíz de datos hasta las carpetas correspondientes a cada fecha. Los archivos con el mismo nombre de días diferentes no deben combinarse en un único directorio. Registrar el código junto con el mercado, intervalo, formato, tamaño y checksum de cada archivo.

Las copias de datos de mercado no transfieren automáticamente las configuraciones de origen y las configuraciones del entorno de trabajo. Revíselas [en una carpeta separada](backup/recovery.md) antes de reemplazar los archivos del entorno de trabajo.

## Contenido recomendado

[Configuración](backup/setup.md)

[Configuración de Hydra](backup/hydra_settings.md)

[Recuperación](backup/recovery.md)
