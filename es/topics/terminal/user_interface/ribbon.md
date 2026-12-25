# Menú principal

Debajo del título de la ventana de [Terminal](../../terminal.md) está la barra de menús: **Conectar**, **Configuraciones**, **Vista** y **Herramientas**. Al final de la barra está el botón **Conectar**: conecta Terminal a todas las [conexiones configuradas](../connection_settings.md) y, mientras la conexión está establecida, se llama **Desconectar**. Mientras Terminal está conectado, la configuración de las conexiones y del emulador no está disponible.

Desde la barra de título puede cambiar el idioma y el tema, abrir la ayuda, comunicar un problema o contactar con el equipo de StockSharp.

![Terminal menú principal 00](../../../images/terminal-main-menu-00.png)

## Opciones del menú

- **Conectar**: conexión y desconexión, [configuración de conexiones](../connection_settings.md) y configuración del emulador, que ejecuta las órdenes con datos de mercado reales sin enviarlas al mercado.
- **Configuraciones**: [configuración general](../settings/common_settings.md) del programa; **Guardar diseño** y **Restablecer diseño**, que devuelve los paneles a sus posiciones originales; [restablecimiento de la configuración](../settings/reset_settings.md); las ventanas **Instrumentos y conexiones** y **Carteras y conexiones**, en las que se asigna a un instrumento o a una cartera la conexión a través de la que se negocia. En **Acerca del programa** puede consultar la versión de Terminal.
- **Vista** — creación y renombrado de [área de trabajo](workspace.md), cambio de tema y apertura de paneles: [Registros](logs.md), [Portafolios](portfolios.md), [Mercado](board_editor.md), **Datos del mercado**, [Noticias](components/news.md) y [Riesgos](risk_management.md).
- **Herramientas**: **Crear un nuevo instrumento**, **Nuevo instrumento de índice** a partir de varios instrumentos e **Instrumento continuo** a partir de futuros de distintos vencimientos; el instrumento creado aparece de inmediato en [Instrumentos](components/instruments.md) del área abierta.

![Terminal menú principal 01](../../../images/terminal-main-menu-01.png)

## Teclas de acceso rápido

| Teclas | Acción |
|---|---|
| **F5** | conectar o desconectar |
| **Ctrl+Shift+C** | configuración de conexiones |
| **Ctrl+S** | guardar el diseño |
| **Ctrl+T** | cambiar el tema |
| **F1** | abrir la ayuda |
| **Alt+C**, **Alt+S**, **Alt+V**, **Alt+T** | abrir los menús **Conectar**, **Configuraciones**, **Vista**, **Herramientas** |
| **F9** | comprar a mercado en el ticket activo [Comprar/Vender](components/buy_sell.md) |
| **F10** | vender a mercado en el ticket activo |
| **Esc** | En el menú abierto — cierre el menú. En un ticket activo — cancele todas las órdenes |

El ticket activo es el ticket del panel **Comprar/Vender** del área de trabajo abierta en ese momento. Las teclas **F9**, **F10** y **Esc** no funcionan mientras el cursor está en un campo de entrada.

> [!WARNING]
> **F9** y **F10** envían al mercado órdenes de mercado reales sin confirmación.

## Contenido recomendado

[Área de trabajo](workspace.md)

[Componentes](components.md)
