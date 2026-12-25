# Restablecer configuración

Si un panel ha desaparecido, primero ábralo desde la cinta o [restablezca en el espacio de trabajo](../user_interface/workspace.md). Un restablecimiento completo afectará también otras configuraciones.

1. Detenga las simulaciones y desconecte la operativa. Cierre Designer y haga una copia de la [carpeta de configuración](settings_directory.md).
2. Vuelva a abrir Designer. En **General**, abra el menú junto a **Configuración** y elija **Restablecer configuración**.
3. Elija **No** para conservar la distribución. **Sí** restablece los ajustes y reinicia Designer.

![Confirmación del restablecimiento con el nombre del archivo](../../../images/designer-reset-dialog.png)

En la versión Avalonia, el reinicio afecta a `settings.json`, las configuraciones de plataforma y el registro. La posición de la ventana, la composición de pestañas abiertas y el estado de los gráficos puede cambiar. Las configuraciones de reconexión podrían necesitar ser reconfiguradas. Las estrategias guardadas, elementos personalizados, indicadores, referencia de instrumento y archivos de historial permanecen en el perfil. Un entorno vacío tras el reinicio no significa pérdida de diagramas. Abra **Esquemas → Ensayo histórico** y seleccione la fila requerida.

## Cómo restaurar su disposición

Cierre el Diseñador, guarde la nueva versión del archivo `settings.json` de forma separada, y restablezca el archivo anterior a partir de una copia de este perfil. Al hacerlo, se restablecerán también otros ajustes del archivo. Antes de reiniciar, tenga en cuenta las configuraciones de conexión automática. Revise el documento activo, los anchos de los paneles, la ruta de historial y el estado de conexión.
