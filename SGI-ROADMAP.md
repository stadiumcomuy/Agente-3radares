# Hoja de ruta SGI: arreglos y mejoras post-despliegue

Lista viva de lo que va apareciendo con el uso real del SGI. Acá solo se registra y se ordena; cada ítem se trabaja después en su propio hilo y su propia rama.

**Tipos:** `bug` (algo funciona mal) · `ux` (funciona, pero cuesta usarlo) · `func` (falta algo).
**Prioridad:** P1 frena la operación · P2 la vuelve más lenta o propensa a errores · P3 mejora deseable.
**Estado:** pendiente · en curso · hecho.

## Resumen

| ID | Área | Tipo | Prio | Título | Estado |
|---|---|---|---|---|---|
| SGI-001 | Devoluciones | func | P2 | Sugerir cliente y pedido a partir del remitente y el artículo | pendiente |
| SGI-002 | Devoluciones | func | P1 | Registrar qué operador cargó cada devolución | pendiente |
| SGI-003 | Devoluciones | func | P2 | Identificar la devolución por número de pedido, además de la guía | pendiente |

## Detalle

### SGI-001 · Sugerir cliente y pedido a partir del remitente y el artículo

- **Área:** tablero de devoluciones (estilo Trello)
- **Contexto:** a veces el paquete llega sin guía ni pedido y logística solo tiene el remitente (nombre y cédula). En esos casos el paquete casi siempre viene abierto, así que también pueden identificar el artículo.
- **Qué se pide:** con remitente (nombre o cédula) más el artículo, el SGI sugiere los candidatos de cliente y pedido para que el operador confirme uno.
- **Criterio de aceptación:**
  - Se puede buscar por cédula, por nombre o por ambos.
  - Se puede agregar el artículo (SKU, modelo, talle) para acotar los resultados.
  - Se muestran los pedidos candidatos con fecha, artículos y estado, ordenados por qué tan bien coinciden.
  - El operador confirma uno y la devolución queda asociada a ese cliente y ese pedido.
  - Si no hay coincidencias, se puede guardar igual como "sin identificar" con los datos que hay.
- **Preguntas abiertas:**
  - ¿La cédula está guardada en el cliente o en el pedido?
  - ¿Cómo comparamos nombres con distinta escritura (tildes, segundo apellido)?
  - ¿Ponemos un límite de antigüedad a los pedidos candidatos?

### SGI-002 · Registrar qué operador cargó cada devolución

- **Área:** devoluciones (alta y cambios)
- **Contexto:** hace falta saber quién cargó cada devolución para que esa persona se haga responsable.
- **Qué se pide:** guardar automáticamente el usuario que crea la devolución, sin que nadie lo escriba a mano, y mostrarlo en la tarjeta.
- **Criterio de aceptación:**
  - Al crear una devolución se guardan el operador y la fecha y hora, tomados de la sesión.
  - La tarjeta y el detalle muestran quién la cargó.
  - Se puede filtrar el tablero por operador.
- **Preguntas abiertas:**
  - ¿Guardamos también quién hizo cada cambio después (mover de columna, editar), como historial?
  - Las devoluciones que ya existen no tienen operador: ¿las marcamos como "sin dato"?

### SGI-003 · Identificar la devolución por número de pedido, además de la guía

- **Área:** devoluciones (alta y búsqueda)
- **Contexto:** hoy la devolución se identifica por la guía del envío. En algunos casos lo que se tiene a mano es el número de pedido, y la guía y el pedido son datos distintos.
- **Qué se pide:** que el SGI encuentre el pedido, con su cliente y sus artículos, a partir del número de pedido, igual que lo hace con la guía.
- **Criterio de aceptación:**
  - Un mismo campo de búsqueda acepta guía o número de pedido y reconoce cuál es, o hay un selector para elegir.
  - Al encontrar el pedido se completan cliente, artículos y guía, si la tiene.
  - En el tablero también se puede buscar por número de pedido.
- **Nota:** va junto con SGI-001; las tres formas de identificar (guía, pedido, remitente más artículo) podrían quedar en un solo buscador.
