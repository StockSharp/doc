# Indexador

> [!NOTE]
> Esta página documenta un bloque de versiones anteriores que la paleta actual de Designer omite.

El elemento se usa para obtener un elemento de una colección con el índice especificado.

### Conectores de entrada

- **Cualquier dato** – colección de elementos.

### Conectores de salida

- **Cualquier dato** - elemento de la colección con el índice especificado en los parámetros.

### Parámetros

- **Índice** - índice del elemento requerido.

## Cómo obtener un nivel en un nuevo diagrama

Para leer el nivel de profundidad del mercado, use el [Conversor](converter.md) con tipo **Libro de órdenes**. En el campo **Propiedad**, establezca `Bids[2].Price` y haga clic en **Aplicar**. Este es el tercer precio de compra. Para el volumen en el mismo nivel, especifique `Bids[2].Volume`. Si hay menos de tres niveles, no se producirá evento de salida. Este método es adecuado para [selección de nivel](../../schema_samples/get_order_book_price_level.md), pero no reemplaza el acceso arbitrario a cualquier colección.

![Precio del tercer nivel de compra en el libro de órdenes](../../../../../../images/designer-depth-property.png)

## Contenido recomendado

[Convertidor](converter.md)
