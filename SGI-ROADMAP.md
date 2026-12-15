# Hoja de ruta SGI: arreglos y mejoras post-despliegue

Lista viva de lo que va apareciendo con el uso real del SGI. Acá solo se registra y se ordena; cada ítem se trabaja después en su propio hilo y su propia rama.

**Tipos:** `bug` (algo funciona mal) · `ux` (funciona, pero cuesta usarlo) · `func` (falta algo).
**Prioridad:** P1 frena la operación · P2 la vuelve más lenta o propensa a errores · P3 mejora deseable.
**Estado:** pendiente · en curso · hecho.
**Revisión de la Capacitación:** última revisión el 15/12 a las 16:11 UTC. El curso está completo: 22 capítulos (A0 a D2), videos paso a paso, glosario de IE y prueba final de 20 preguntas. Todo queda en commits locales de la rama `feat/curso-online`, sin subir. Las guías del curso ya se corrigieron (IE-05D, IE-02A1, SRE, cuenta de sucursal), y los videos no necesitaban cambios.
**Ojo para las sesiones de trabajo:** según la sesión de capacitación, la carpeta del SGI en la PC de Fernando no es un repositorio git. Dos sesiones que trabajen a la vez tocan los mismos archivos, sin una copia propia cada una.

## Antes de habilitar usuarios: revisar en producción

Esto lo juntó la capacitación (D2, `evaluador.md`, sección 6). Nada se comprobó en producción. Cada punto se comprueba o se decide antes de dar el primer acceso.

| Qué | Por qué importa | Ítem |
|---|---|---|
| Versión instalada | El curso se validó en la 1.45.2. La 1.46.0 (11/12) agrega el estado «Sin ingreso a Encuentra» y no cambia ningún paso | — |
| Calendario «Celda de Incidencias» con horario | Sin horario, los relojes de los equipos centrales no avanzan | SGI-021 |
| Feriados cargados | Sin ellos, el 25/12 cuenta como día hábil | SGI-021 |
| Cortes de retiro | Sin ellos, la IE-05 no controla si el courier retira | SGI-053 |
| Cálculo de la promesa encendido | Apagado, la promesa sale «—» en todas las pantallas | SGI-048 |
| Nivel de acceso de Marcelo | Operador o administrador: cambia su menú | SGI-047 |
| Pases de Logística a Stock | El motor los devuelve solo: protegerlos o trabajar con tareas | SGI-060 |
| Tarea a sucursal desde depósito 0 | Da error. Mientras tanto, se llama y se deja una nota | SGI-059 |
| Dónde se publican los videos del curso | Son unos 180 MB y hoy se ven sin iniciar sesión, con solo tener el enlace (`public/`). Hay que decidir dónde se sirven en producción | — |

**Origen:** si no se aclara, el ítem salió de la operación. «Capacitación» = lo encontró la sesión Capacitación SGI al recrear los procesos (capítulos A0–B4…).

## Resumen

| ID | Área | Tipo | Prio | Título | Estado |
|---|---|---|---|---|---|
| SGI-001 | Devoluciones | func | P2 | Sugerir cliente y pedido a partir del remitente y el artículo | pendiente |
| SGI-002 | Devoluciones | func | P1 | Registrar quién hace cada cosa en las devoluciones (alta y cambios) | pendiente |
| SGI-003 | Devoluciones | func | P2 | Identificar la devolución por número de pedido, además de la guía | pendiente |
| SGI-004 | Integración Arrow | func | P2 | Sugerir los últimos pedidos del cliente a partir del email o el teléfono que manda Arrow | pendiente |
| SGI-005 | Envíos y couriers | ux | P3 | Mesa de envíos: resumen por courier de paquetes en su poder sin entregar (segunda etapa) | pendiente |
| SGI-006 | Envíos y couriers | func | P2 | Integrar el tracking de Hop al SGI | pendiente |
| SGI-007 | Registro de bultos | bug | P1 | Una incidencia física registrada después de vincular el bulto no pasa el caso a «Con excepción» | pendiente |
| SGI-008 | Registro de bultos | bug | P1 | Al desvincular un bulto, su historial pierde el vínculo y la incidencia física | pendiente |
| SGI-009 | Registro de bultos | bug | P2 | El historial muestra el vínculo automático como hecho por «Usuario eliminado» | pendiente |
| SGI-010 | Registro de bultos | ux | P3 | El aviso de confirmación dice «Se ejecutó…» antes de confirmar | pendiente |
| SGI-011 | Todo el SGI | ux | P3 | Errores del sistema que siguen apareciendo en inglés | pendiente |
| SGI-012 | Tareas (Bandeja) | bug | P2 | El número rojo de la Bandeja no cuenta las tareas Recibidas | pendiente |
| SGI-013 | Tareas / Ayuda | bug | P2 | La Ayuda dice que «En proceso» de la sucursal pasa la incidencia a En progreso, y no pasa | pendiente |
| SGI-014 | Tareas (permisos) | bug | P2 | La API deja que alguien del SGI inicie una tarea de sucursal | pendiente |
| SGI-015 | Casos | ux | P3 | «Restituir stock» figura como obligatorio pero se puede omitir | pendiente |
| SGI-016 | Incidencias (permisos) | ux | P3 | Error engañoso al tomar una incidencia de otro equipo | pendiente |
| SGI-017 | Menú / permisos | ux | P3 | Todos ven «Sincronización» en el menú | pendiente |
| SGI-018 | Primeros pasos | ux | P3 | La Visita guiada se recuerda por navegador, no por usuario | pendiente |
| SGI-019 | Comunicados a sucursales | func | P2 | «Todas las sucursales» llega solo a las que tienen el widget instalado | pendiente |
| SGI-020 | Sucursales (datos) | bug | P2 | Lista de sucursales con nombres repetidos y errores de tipeo | pendiente |
| SGI-021 | Medición (calendarios) | bug | P1 | Calendarios sin horario ni feriados: los relojes de SLA se calculan mal | pendiente |
| SGI-022 | Medición | ux | P3 | El SRE se llama distinto en pantalla y en la documentación | pendiente |
| SGI-023 | Reportes (permisos) | ux | P3 | Todo el equipo central ve la actividad de cada persona en Reportes | pendiente (decisión) |
| SGI-024 | Widget de sucursal | bug | P2 | Aviso falso de «Sin conexión» mientras se espera la aprobación del dispositivo | pendiente |
| SGI-025 | Widget de sucursal | bug | P2 | «No puedo» rechaza la tarea sin pedir motivo | pendiente |
| SGI-026 | Widget de sucursal | func | P3 | Altas de dispositivo aprobadas que nunca se conectaron quedan vivas | pendiente |
| SGI-027 | Textos y documentación | bug | P2 | Textos de pantalla y fichas de rol desactualizados (botón que no existe, paso que no existe) | pendiente (IE-05D en curso, sesión aparte) |
| SGI-028 | Mesa de Logística | bug | P2 | «Requiere acción» solo muestra severidad Crítica o Alta: las de severidad Media no aparecen en ninguna columna | pendiente |
| SGI-029 | Mesa de Logística | ux | P3 | Acciones de las tarjetas: «Resolver» igual a «Ver», «En riesgo» sin acciones, sin botón para el courier | pendiente |
| SGI-030 | Mesa de Logística | ux | P3 | El número «Depósito 0» también cuenta los rechazos de Encuentra (IE-02A1) | pendiente (decisión) |
| SGI-031 | Ambiente de práctica | bug | P3 | El panel de cobertura consulta el stock real de Encuentra desde el ambiente de práctica | pendiente |
| SGI-032 | Casos (CX) | bug | P2 | «Casos esperando» quedó inutilizable: no hay forma de dejar un caso esperando hasta una fecha | pendiente |
| SGI-033 | Casos (CX) | bug | P2 | El cierre con «Espera» dice que resuelve la incidencia, pero vuelve a Logística | pendiente (decisión) |
| SGI-034 | Atención al Cliente / Arrow | bug | P2 | Un caso abierto desde la pestaña de Arrow le llega a CX como «Logística lo pasó a CX» | pendiente |
| SGI-035 | Casos (CX) | bug | P2 | Si el pedido ya pasó por CX, la tarjeta muestra la nota vieja y no la del nuevo escalamiento | pendiente |
| SGI-036 | Atención al Cliente | ux | P2 | «Quitar de la mesa» borra el seguimiento sin confirmar ni dejar deshacer | pendiente |
| SGI-037 | Atención al Cliente | ux | P3 | «Abrir caso y pasar a CX» no confirma que se creó el caso | pendiente |
| SGI-038 | Textos | ux | P3 | Textos en «usted» o en tercera persona en lugar de voseo, y código de alerta repetido en la tarjeta | pendiente |
| SGI-039 | Incidencias (Stock) | bug | P2 | Al pasar una incidencia a Stock sigue «Asignada a Bernardo» | pendiente |
| SGI-040 | Stock y catálogo | func | P3 | Ninguna regla le abre incidencias a Stock: su mesa está casi siempre vacía | pendiente (decisión) |
| SGI-041 | Seguridad (web) | bug | P1 | La versión instalada de Next.js tiene una vulnerabilidad de seguridad conocida | pendiente (verificar) |
| SGI-042 | Coordinación courier | ux | P2 | La columna «Último aviso» muestra lo último que informó el courier, no el último reclamo de Will | pendiente |
| SGI-043 | Sincronización | bug | P2 | «Subir CSV» sube el archivo apenas se elige, sin confirmar, y puede abrir y cerrar incidencias | pendiente |
| SGI-044 | Sincronización / Torre de Control | bug | P2 | Si nunca hubo sincronización, Sincronización muestra «Sin datos» en gris y la Torre avisa «DATOS ATRASADOS» | pendiente |
| SGI-045 | Incidencias IE-07 | bug | P2 | Clasificar como IE-07 no pasa la incidencia a Técnico, y la IE-07 no tiene resoluciones propias | pendiente |
| SGI-046 | Técnico (permisos) | ux | P3 | Técnico no tiene en el menú Modos operativos ni Interruptores, aunque los puede abrir por dirección | pendiente (decisión) |
| SGI-047 | Gerencia (permisos) | ux | P2 | Nivel de acceso de Marcelo: la Ayuda dice administrador, el usuario es operador | pendiente (decisión) |
| SGI-048 | Medición (promesa) | bug | P2 | La promesa muestra 100 % con la mayoría de las líneas sin medir, y «Sin evidencia: 0» es de otra semana | pendiente |
| SGI-049 | Reportes | ux | P3 | «Sucursal» suma el depósito central en el Panel Ejecutivo y lo separa en el Tablero | pendiente |
| SGI-050 | Panel Ejecutivo | ux | P3 | El Panel Ejecutivo no se actualiza solo ni dice a qué hora se tomaron los datos | pendiente |
| SGI-051 | Juego de sucursales | ux | P3 | El Juego da medallas y «sucursal de la semana» con 0 % de resultados | pendiente |
| SGI-052 | Reportes | func | P3 | No hay exportación ni envío de reportes por correo | pendiente |
| SGI-053 | Couriers (cortes de retiro) | bug | P1 | No hay cortes de retiro cargados: el sistema no detecta cuando un courier no retira | pendiente (verificar) |
| SGI-054 | Usuarios (seguridad) | bug | P2 | Un usuario nuevo no está obligado a cambiar la contraseña, y la única regla es tener 8 caracteres | pendiente |
| SGI-055 | Configuración (auditoría) | func | P2 | Los cambios de configuración no se ven, varios ni se registran, y se guardan sin confirmar ni motivo | pendiente |
| SGI-056 | Usuarios | ux | P3 | Desactivar a alguien no avisa si tiene trabajo abierto | pendiente |
| SGI-057 | Comunicados | bug | P3 | Apagar Comunicados no oculta los ya enviados | pendiente |
| SGI-058 | Diálogos (accesibilidad) | ux | P3 | Los avisos amarillos de los diálogos casi no se leen en modo claro | pendiente |
| SGI-059 | Tareas a sucursal | bug | P1 | Desde un pedido en depósito 0 no se le puede mandar una tarea a una sucursal | pendiente |
| SGI-060 | Incidencias (motor) | bug | P2 | Lo que Logística pasa a Stock vuelve solo a Logística, sin aviso | pendiente (decisión) |
| SGI-061 | Pedidos (ficha) | bug | P2 | Un pedido cancelado figura «Entregado a tiempo» en la ficha | pendiente |
| SGI-062 | Atención al Cliente | ux | P3 | «Cancelada: Pedido cancelado en Encuentra» parece que no queda nada por hacer, y el cliente sigue esperando | pendiente |
| SGI-063 | Notas de incidencia | ux | P2 | La nota agregada no aparece al volver a la ficha: queda escondida en «Ver investigación» | pendiente |
| SGI-064 | Incidencias (pase de grupo) | func | P3 | «Pasar a otro grupo» no tiene campo de nota | pendiente |
| SGI-065 | Técnico (permisos) | bug | P3 | El contador de la Bandeja de Técnico da error 403 | pendiente (verificar) |
| SGI-066 | Incidencia (pantalla) | bug | P2 | En incidencias cortas, la cabecera se achica y se agranda sola al bajar, y los clics caen en otro lado | en curso (sesión aparte) |
| SGI-067 | Comunicados (pantalla) | bug | P2 | En pantallas bajas, «Nuevo comunicado» deja el botón de enviar cortado y no se puede llegar | en curso (sesión aparte) |
| SGI-068 | Atención al Cliente | bug | P3 | «Escalar a CX» aparece en gris en el menú | pendiente (verificar) |

## Detalle

### SGI-001 · Sugerir cliente y pedido a partir del remitente y el artículo

- **Área:** tablero de devoluciones (estilo Trello)
- **Contexto:** a veces el paquete llega sin guía ni pedido y logística solo tiene el remitente (nombre y cédula). En esos casos el paquete casi siempre viene abierto, así que también pueden identificar el artículo.
- **Qué se pide:** con remitente (nombre o cédula) más el artículo, el SGI sugiere los candidatos de cliente y pedido para que el operador confirme uno.
- **Criterio de aceptación:**
  - Se puede buscar por cédula, por nombre o por ambos.
  - Se puede agregar el artículo (SKU, modelo, talle) para acotar los resultados.
  - Se muestran los pedidos candidatos de los últimos 90 días con fecha, artículos y estado, ordenados por qué tan bien coinciden.
  - El operador confirma uno y la devolución queda asociada a ese cliente y ese pedido.
  - Si no hay coincidencias, se puede guardar igual como "sin identificar" con los datos que hay.
- **Respuestas:**
  - La cédula está en Fenicio y en Mercado Libre, que la tiene porque factura esas ventas. La búsqueda por cédula tiene que cubrir los pedidos de los dos canales.
  - Solo se sugieren pedidos de los últimos 90 días, igual que en SGI-004.
- **A confirmar con Leo:** de dónde se toma el cliente con su cédula: del sistema de facturación o de Fenicio. Leo va a pasar ese dato o ese acceso; se define antes de implementar.
- **Reglas de coincidencia (definidas):**
  - **Si hay cédula, manda la cédula.** Alcanza con ella para identificar al cliente.
  - **Sin cédula, el nombre solo no alcanza** (hay muchos "Fernando Delgado"). Se busca nombre más artículo, siempre dentro de los últimos 90 días: "este artículo, comprado por Fernando Delgado, en los últimos 90 días". Así se acota a pocos candidatos.
  - Los nombres se comparan sin tildes y sin distinguir mayúsculas.
- **Campo de cédula:**
  - Se escribe de muchas formas (por ejemplo `1.234.567-8`, `12345678` o `1234567 8`): con puntos en los miles, guion o espacio antes del dígito verificador.
  - Al ingresarla, el campo le quita todo el formato y deja solo los números, dígito verificador incluido, escritos igual que en la base. Así coincide siempre.
  - Las cédulas de la base se comparan con el mismo formato, sin puntos, guion ni espacios.
  - Si la cédula no es válida (dígito verificador incorrecto o largo equivocado), el campo lo avisa.
  - Va junto con la confirmación de Leo: hay que ver cómo está guardada la cédula en la fuente que se use.

### SGI-002 · Registrar quién hace cada cosa en las devoluciones

- **Área:** devoluciones (alta y cambios)
- **Contexto:** hace falta saber quién cargó cada devolución, y quién hizo cada cambio después, para que cada uno se haga responsable de lo que hizo.
- **Qué se pide:** el sistema guarda solo, sin que nadie lo escriba, qué usuario hizo cada acción sobre una devolución y cuándo. Se ve en la tarjeta.
- **Criterio de aceptación:**
  - Al crear una devolución se guardan el operador y la fecha y hora, tomados de la sesión.
  - Cada cambio posterior (mover de columna, editar datos, asociar o cambiar el pedido, comentar, cerrar) queda en un historial con operador, fecha y hora, y qué cambió (de qué valor a qué valor).
  - El historial no se puede editar ni borrar.
  - La tarjeta muestra quién la cargó; el detalle muestra el historial completo.
  - Se puede filtrar el tablero por operador.
- **Respuestas:**
  - Sí se registra quién hace cada cosa, no solo quién la cargó.
  - Las devoluciones que ya existen quedan como "sin dato" en operador; no se les asigna nadie a mano. El historial arranca desde que esto se ponga en marcha.

### SGI-003 · Identificar la devolución por número de pedido, además de la guía

- **Área:** devoluciones (alta y búsqueda)
- **Contexto:** hoy la devolución se identifica por la guía del envío. En algunos casos lo que se tiene a mano es el número de pedido, y la guía y el pedido son datos distintos.
- **Qué se pide:** que el SGI encuentre el pedido, con su cliente y sus artículos, a partir del número de pedido, igual que lo hace con la guía.
- **Criterio de aceptación:**
  - Un mismo campo de búsqueda acepta guía o número de pedido y reconoce cuál es, o hay un selector para elegir.
  - Al encontrar el pedido se completan cliente, artículos y guía, si la tiene.
  - En el tablero también se puede buscar por número de pedido.
- **Nota:** va junto con SGI-001; las tres formas de identificar (guía, pedido, remitente más artículo) podrían quedar en un solo buscador.

### SGI-004 · Sugerir los últimos pedidos del cliente a partir del email o el teléfono que manda Arrow

- **Área:** integración con Arrow (endpoint)
- **Contexto:** Arrow es la herramienta por donde entran las consultas de los clientes (WhatsApp, chat). Arrow manda nombre, teléfono y email, o a veces solo uno de los dos (email o teléfono). Hoy, quien atiende desde ese endpoint tiene que preguntarle el número de pedido al cliente.
- **Qué se pide:** si llega email o teléfono, el SGI busca las ventas asociadas y sugiere el pedido, para que quien atiende llegue directo sin preguntárselo al cliente.
- **Criterio de aceptación:**
  - Busca por email, por teléfono o por ambos, según lo que llegue.
  - Devuelve las 2 o 3 últimas ventas (la más reciente primero), solo de los últimos 90 días.
  - Cada sugerencia muestra número de pedido, fecha, artículos y estado, y lleva al pedido con un clic.
  - Si no hay ventas en esos 90 días, lo dice claramente y deja buscar a mano.
- **Respuestas:**
  - Teléfonos: se normalizan igual que la cédula. Se sacan espacios, guiones, `+598` y el 0 inicial, y se comparan los 8 números que quedan (`+598 99 123 456`, `099123456` y `99 123 456` son el mismo).
  - Si el email y el teléfono llevan a clientes distintos, se muestran los dos y cada sugerencia indica si salió por email o por teléfono. **El email tiene prioridad**: es el dato obligatorio en Fenicio, de donde salen los emails, así que es el más confiable. Primero van las coincidencias por email y después las de teléfono.
  - Los 90 días quedan fijos, no configurables. Igual en SGI-001.
- **A confirmar con Leo:** cómo vienen guardados los teléfonos (y los emails) en la base que pase Leo. La normalización se ajusta a ese formato: lo que llega de Arrow se transforma para que quede igual que en la base.
- **Rendimiento:** con 90 días el volumen no debería ser problema: la búsqueda filtra primero por un email o teléfono concreto, que devuelve pocos pedidos por cliente. Para que sea rápida, email, teléfono, cédula y fecha tienen que estar indexados. Si se consulta la API de Fenicio en vivo en vez de una copia local, la demora depende de la API, no de la ventana de días.
- **Nota:** usa la misma lógica de "datos de contacto → pedidos candidatos" que SGI-001 (cédula y nombre). Conviene que las dos compartan un solo servicio de búsqueda de pedidos.

### SGI-005 · Mesa de envíos: resumen de lo que tiene cada courier sin entregar

- **Área:** envíos y couriers
- **Quién la usa:** Will, el operador de envíos y couriers.
- **Contexto:** Will tiene dos páginas:
  - **Bandeja de mapeo de couriers (está trabajada):** la usa para que se cumplan los levantes. Cruza tres cosas por plataforma: los levantes que deberían generarse, los que se generaron en el cross-docking y los que se cumplieron o no. Su objetivo es que los couriers pasen por cada sucursal a levantar los pedidos preparados.
  - **Mesa del usuario de envíos y couriers (no está optimizada):** hoy no aporta valor.
  - La otra punta del proceso hoy no se sigue: los paquetes que ya tiene el courier y que todavía no le entregó al cliente.
- **Decisión:** camino A. La bandeja sigue siendo donde se trabajan los levantes. La mesa pasa a ser el resumen de la segunda etapa del trabajo de Will: controlar lo que cada courier tiene en su poder y no entregó.
- **Cómo se usa:** no es un trabajo pedido por pedido. Es un control para poder decir "lo tengo bajo control" y reclamarle al courier. Will habla con cada courier (todos los días o una vez por semana, a definir) y le dice, por ejemplo: "¿qué pasa que tenés 10 pedidos vencidos de la fecha prometida?". Necesita saber cuáles son y por qué están así, nada más.
- **Qué se pide:** una tarjeta por courier, con los datos tomados del tracking de cada courier:
  - cuántos paquetes tiene en su poder;
  - cuántos de esos todavía no entregó, y cuántos ya pasaron la fecha prometida al cliente;
  - qué antigüedad tienen (por ejemplo: hasta 3 días, de 4 a 7, más de 7).
  - Al tocar la tarjeta se abre la lista de esos pedidos, con el filtro ya puesto, para tenerla a mano cuando le reclama al courier.
- **Resumen diario para el courier:** igual que hoy con los levantes, cada tarjeta genera un resumen del día listo para copiar y pegar. Will lo manda al courier por mail o por WhatsApp, sin armar nada a mano. Por ejemplo:
  > **DAC · pendientes de entrega al 09/12**
  > Tenés 25 paquetes sin entregar; 10 vencidos de la fecha prometida.
  > Vencidos: 12345 (guía 998877, 5 días) · 12350 (guía 998880, 3 días) · …
  > ¿Nos confirmás el estado y la fecha de entrega de cada uno?
- **Criterio de aceptación:**
  - Hay una tarjeta por courier con los números de arriba, actualizados con el tracking.
  - Cada tarjeta tiene un botón "Copiar resumen" que copia el texto del día al portapapeles, con un formato que se vea bien pegado tanto en un mail como en WhatsApp (texto simple, sin tablas).
  - Al copiar el resumen se registra un evento **"reclamo al courier"** en cada pedido incluido, con fecha y hora, courier y usuario (Will).
  - En el detalle de cada pedido se ven sus reclamos ("reclamado a DAC el 09/12 y el 11/12"), y en la tarjeta del courier cuántos reclamos lleva cada pedido vencido.
  - Estos registros no se editan ni se borran: son la base para automatizar los reclamos el año que viene.
  - Cada número abre la lista filtrada de los pedidos que cuenta.
  - Los vencidos se destacan.
- **Cuándo:** segunda etapa, cuando los levantes ya estén sistematizados en el SGI.
- **Lo que confirmó la Capacitación (C6 «Courier / Flex»):**
  - La «bandeja» donde trabaja Will en el SGI se llama **Coordinación courier**: ahí están los lotes de levantes y los contactos de cada courier.
  - La **Mesa Courier / Flex** está casi siempre vacía porque sus números filtran incidencias del grupo Courier, y ninguna regla le asigna incidencias: las de courier son de Logística y de CX. Coincide con el diagnóstico de este ítem: es la mesa que hay que transformar en el resumen por courier.
  - En el ambiente de práctica ningún courier tiene integración y no hay horas límite configuradas. Situaciones como «Vencido sin levantar», «Intento fallido», «Encuentra no lo registró» o «Levantado» no se pudieron ver. Antes de implementar, confirmar en producción qué couriers están integrados (ver SGI-027).
  - Relacionado: SGI-042 («Último aviso» debería mostrar el último reclamo de Will, que es lo que registra este ítem).
- **Nota:** el registro de reclamos sigue la misma idea que el historial de SGI-002 (quién hizo qué y cuándo, sin poder borrarlo). Conviene que los dos usen el mismo registro de eventos.
- **Respuestas:**
  - Couriers con tracking en el SGI hoy, cada uno con su propia tarjeta:
    1. DAC
    2. UES
    3. PedidosYa
    4. Mercado Libre (envíos de Mercado Libre)
    5. Flex (Mercado Libre Flex), separado de Mercado Libre
  - Registro de reclamos: cada vez que Will copia el resumen queda registrado un reclamo en cada pedido incluido, para después poder ver "lo reclamé tal día y tal día". El objetivo a mediano plazo (2027) es automatizar estos reclamos, y para eso estos registros tienen que existir desde ahora.
  - El reclamo se registra al copiar el resumen. El SGI no puede saber si después se mandó o no, así que copiar cuenta como reclamar.
  - Fecha prometida: no sale de Fenicio, Mercado Libre ni del courier. Es una definición propia (el plazo prometido) que casi seguro ya está configurada en el SGI. Al implementar, verificar dónde está y usar esa misma regla. Si no existe, se define ahí.
  - Falta integrar **Hop**: se trabaja aparte en SGI-006. Hasta que esté integrado, su tarjeta no tiene datos.

### SGI-006 · Integrar el tracking de Hop al SGI

- **Área:** envíos y couriers
- **Contexto:** DAC, UES, PedidosYa, Mercado Libre y Flex ya mandan su tracking al SGI. Hop todavía no.
- **Qué se pide:** integrar el tracking de Hop igual que el de los otros couriers, para que sus envíos aparezcan en la bandeja de mapeo y en la mesa de envíos (SGI-005).
- **Criterio de aceptación:**
  - Los envíos despachados por Hop se asocian a su pedido en el SGI.
  - El estado de cada envío de Hop (levantado, en camino, entregado, devuelto, etc.) se actualiza en el SGI, convertido a los mismos estados que usan los otros couriers.
  - Hop aparece en la bandeja de mapeo y tiene su tarjeta en la mesa de envíos, igual que los demás.
- **Preguntas abiertas:**
  - ¿Hop tiene API o webhook de tracking? ¿Quién consigue el acceso y la documentación?
  - ¿Con qué número se identifica un envío en Hop (guía propia, número de pedido)?

### SGI-007 · Una incidencia física registrada después de vincular el bulto no pasa el caso a «Con excepción»

- **Área:** registro de bultos · **Origen:** Capacitación, B3 (Devoluciones)
- **Qué pasa:** el resultado depende del orden en que Logística hace las cosas.
  - Si registra la incidencia física **antes** de vincular el bulto, el caso pasa a «Con excepción».
  - Si la registra **después**, solo queda como comentario y el caso sigue como si nada. La incidencia no se ve y nadie la atiende.
- **Por qué es P1:** en la operación real el orden no siempre se respeta. La guía enseña a hacerlo antes, pero eso no alcanza para evitar el error.
- **Qué se pide:** que una incidencia física lleve el caso a «Con excepción» siempre, sin importar si se registra antes o después de vincular el bulto.
- **Criterio de aceptación:**
  - Registrar la incidencia física después de vincular el bulto pasa el caso a «Con excepción», igual que si se hace antes.
  - La incidencia queda registrada como incidencia, no solo como comentario.
  - Revisar los casos que ya quedaron con la incidencia como simple comentario y corregirlos o listarlos para revisión.
  - La guía deja de depender del orden; se puede simplificar ese paso.

### SGI-008 · Al desvincular un bulto, su historial pierde el vínculo y la incidencia física

- **Área:** registro de bultos · **Origen:** Capacitación, B3 (Devoluciones)
- **Qué pasa:** cuando se desvincula un bulto, desaparecen de su historial el vínculo que tuvo y la incidencia física que se le registró.
- **Por qué importa:** se pierde la trazabilidad, es decir, no se puede saber qué pasó con el bulto ni quién lo hizo. Va en contra de lo definido en SGI-002, donde el historial no se edita ni se borra.
- **Qué se pide:** desvincular no borra nada; agrega un evento nuevo al historial.
- **Criterio de aceptación:**
  - Después de desvincular, el historial del bulto sigue mostrando el vínculo anterior (con quién y cuándo) y la incidencia física.
  - La desvinculación queda como un evento más, con usuario, fecha y hora.
- **Nota:** mismo historial de eventos que SGI-002 y SGI-005.

### SGI-009 · El historial muestra el vínculo automático como hecho por «Usuario eliminado»

- **Área:** registro de bultos · **Origen:** Capacitación, B3 (Devoluciones)
- **Qué pasa:** cuando el sistema vincula un bulto solo, el historial dice que lo hizo «Usuario eliminado». Confunde: parece que lo hizo una persona que ya no existe.
- **Qué se pide:** las acciones automáticas tienen que figurar como hechas por el sistema.
- **Criterio de aceptación:**
  - El vínculo automático aparece como «Sistema» (o «Automático»), con fecha y hora.
  - «Usuario eliminado» aparece solo cuando de verdad lo hizo un usuario que después se dio de baja.
  - Revisar otras acciones automáticas que puedan tener el mismo problema.

### SGI-010 · El aviso de confirmación dice «Se ejecutó…» antes de confirmar

- **Área:** registro de bultos · **Origen:** Capacitación, B3 (Devoluciones)
- **Qué pasa:** el aviso que pide confirmar una acción dice «Se ejecutó…», como si ya estuviera hecha, cuando todavía no se confirmó.
- **Qué se pide:** que el aviso pregunte antes y confirme después.
- **Criterio de aceptación:**
  - Antes de confirmar, el aviso pregunta en futuro, por ejemplo: «¿Desvincular el bulto X del caso Y?», con los botones «Desvincular» y «Cancelar».
  - Solo después de confirmar aparece «Se desvinculó el bulto X».
  - Revisar los demás avisos de confirmación del SGI que puedan tener el mismo texto.

### SGI-011 · Errores del sistema que siguen apareciendo en inglés

- **Origen:** Capacitación, A2, B1, B2 y B3
- **Área:** todo el SGI (se vio en bultos, casos, tareas e incidencias)
- **Qué pasa:** varios mensajes de error de la API siguen en inglés y la pantalla traduce solo algunos. Lo encontró la Capacitación SGI en cuatro capítulos: A2 (Incidencias), B1 (Tareas), B2 (Casos) y B3 (Devoluciones).
- **Qué se pide:** todos los errores que ve el operador, en español y con texto que diga qué pasó y qué hacer.
- **Criterio de aceptación:**
  - Los errores de la API de incidencias, tareas, casos y devoluciones/bultos se muestran en español.
  - Si llega un error que no está traducido, se muestra un mensaje genérico en español (por ejemplo: «No se pudo completar la acción. Probá de nuevo o avisá a soporte.») y el original en inglés queda guardado en el registro técnico, no en pantalla.

### SGI-012 · El número rojo de la Bandeja no cuenta las tareas Recibidas

- **Área:** tareas (Bandeja) · **Origen:** Capacitación, B1 (Tareas)
- **Qué pasa:** cuando alguien responde una tarea y esta queda en Recibida, el contador rojo baja (en la prueba, de 9 a 8) aunque la tarea sigue abierta.
- **Por qué importa:** el número subestima el trabajo pendiente y una tarea abierta puede quedar olvidada.
- **Criterio de aceptación:** el contador cuenta todas las tareas abiertas que le tocan al usuario, incluidas las Recibidas. Baja solo cuando la tarea se completa o se rechaza.
- **Pregunta abierta:** ¿el contador tiene que mostrar todo lo abierto, o solo lo que espera una acción de ese usuario? Según la respuesta, Recibida cuenta o no.

### SGI-013 · La Ayuda dice que «En proceso» de la sucursal pasa la incidencia a En progreso, y no pasa

- **Área:** tareas de sucursal / Ayuda del SGI · **Origen:** Capacitación, B1 (Tareas)
- **Qué pasa:** según la Ayuda, cuando la sucursal toca «En proceso», la incidencia pasa a En progreso. En la prueba, la incidencia siguió en Abierto.
- **Qué se pide:** decidir cuál es el comportamiento correcto y alinear las dos cosas: o el sistema pasa la incidencia a En progreso, o se corrige la Ayuda.
- **Pregunta abierta:** ¿cuál de los dos es el correcto?

### SGI-014 · La API deja que alguien del SGI inicie una tarea de sucursal

- **Área:** tareas (permisos) · **Origen:** Capacitación, B1 (Tareas)
- **Qué pasa:** la pantalla no le muestra ese botón a un usuario del SGI, pero la API lo acepta. En la prueba la tarea quedó En curso sin que la sucursal respondiera.
- **Por qué importa:** el permiso solo está en la pantalla, no en el sistema. Una tarea puede figurar como tomada por la sucursal sin que la sucursal la haya tomado.
- **Criterio de aceptación:** la API rechaza (con error en español) que alguien que no es de la sucursal inicie una tarea de sucursal. Revisar si otras acciones tienen el mismo hueco.

### SGI-015 · «Restituir stock» figura como obligatorio pero se puede omitir

- **Área:** casos · **Origen:** Capacitación, B2 (Casos)
- **Qué pasa:** «Restituir stock» se muestra como paso obligatorio, pero se puede omitir. Los demás pasos obligatorios no se pueden omitir. La excepción tiene sentido cuando nada vuelve a stock, pero la pantalla no lo dice.
- **Qué se pide:** que la pantalla refleje la regla real: obligatorio salvo que nada vuelva a stock, y al omitirlo se pide el motivo.
- **Criterio de aceptación:** la etiqueta del paso explica la excepción, y omitirlo exige motivo y queda en el historial.

### SGI-016 · Error engañoso al tomar una incidencia de otro equipo

- **Área:** incidencias (permisos) · **Origen:** Capacitación, A2 (Incidencias)
- **Qué pasa:** cuando alguien de otro equipo intenta tomar una incidencia, el error dice que le falta el rol de operador. La causa real es que no pertenece al equipo responsable.
- **Criterio de aceptación:** el mensaje dice la causa real, por ejemplo: «Esta incidencia es del equipo Logística. Solo ese equipo puede tomarla.»

### SGI-017 · Todos ven «Sincronización» en el menú

- **Área:** menú / permisos · **Origen:** Capacitación, A3 (Primeros pasos)
- **Qué pasa:** todos los usuarios ven «Sincronización» en el menú, aunque según la Ayuda sirve para cargar a mano el archivo de Encuentra.
- **Qué se pide:** que la carga manual la vean solo quienes la usan. Si los demás necesitan saber si los datos están al día, mostrarles solo el estado de la última actualización.
- **Pregunta abierta:** ¿quién tiene que poder cargar el archivo de Encuentra a mano?
- **Relacionado:** SGI-043. «Subir CSV» no pide confirmación, así que cualquiera que llegue a esa pantalla puede cambiar datos con un clic.

### SGI-018 · La Visita guiada se recuerda por navegador, no por usuario

- **Área:** primeros pasos · **Origen:** Capacitación, A3 (Primeros pasos)
- **Qué pasa:** si alguien cambia de PC o borra los datos del navegador, le vuelve a aparecer la Visita guiada.
- **Qué se pide:** guardar que el usuario ya la vio en su cuenta, no en el navegador.

### SGI-019 · «Todas las sucursales» llega solo a las que tienen el widget instalado

- **Área:** comunicados a sucursales · **Origen:** Capacitación, B4 (Mensajes y comunicados)
- **Qué pasa:** un comunicado a «Todas las sucursales» les llega solo a las sucursales que tienen el widget instalado. Las otras no se enteran, y quien lo manda no se da cuenta.
- **Qué se pide:**
  - Confirmar que en producción todas las sucursales tienen el widget.
  - Al mandar a «Todas», avisar a cuántas les va a llegar y cuáles no tienen widget («Llega a 28 de 30; faltan: …»).
- **Criterio de aceptación:** el envío muestra a cuántas sucursales llegó, y el «Leído por X de Y» cuenta sobre el total real de sucursales.

### SGI-020 · Lista de sucursales con nombres repetidos y errores de tipeo

- **Área:** sucursales (datos maestros) · **Origen:** Capacitación, B4 y C4
- **Qué pasa:** hay nombres repetidos («Montevideo - Centro», «Paso Molino», «Unión») y errores de tipeo («Shoppint Tres Cruces», «Shopping Termina»). Se ve en los comunicados, en la lista de «Nuevo caso» de Atención al Cliente y en Coordinación courier (C6).
- **Qué se pide:** corregir los nombres y unificar los repetidos, revisando antes qué tareas, comunicados y widgets cuelgan de cada uno para no perder nada.
- **Pregunta abierta:** los repetidos ¿son la misma sucursal cargada dos veces, o sucursales distintas con el mismo nombre (por ejemplo, un local y su depósito)?

### SGI-021 · Calendarios sin horario ni feriados: los relojes de SLA se calculan mal

- **Área:** medición (calendarios y relojes SRI/SRE) · **Origen:** Capacitación, B5 (Cómo nos medimos) y C9 (Administración)
- **Qué pasa:**
  - En el ambiente de práctica, el calendario de la celda de incidencias no tiene horario cargado. Por eso el SRI muestra a la vez «Consumido: 0m / 30m» y «Vencido hace 3 h».
  - Ningún calendario tiene feriados cargados, por ejemplo el 25 de diciembre.
- **Por qué es P1:** si en producción pasa lo mismo, los relojes cuentan horas que no son laborables y las métricas salen mal. El 25/12 y el 1/1 están cerca.
- **Confirmado en C9 (Administración):** el calendario «Celda de Incidencias» (`INCIDENT_CELL`) tiene los siete días en «Cerrado». Lo usan el reloj SRI y el SRE de los siete grupos centrales, así que en práctica esos relojes no avanzan y nada vence. Hay otro calendario, «Cell Incidencias» (`CELL_INCIDENCIAS`), de lunes a viernes de 9 a 18, que según los parámetros ningún reloj usa. Parece un duplicado: hay que dejar uno solo, con horario, y apuntar los relojes a ese.
- **Qué se pide:**
  - Confirmar que en producción cada calendario tiene su horario.
  - Cargar los feriados de Uruguay en todos los calendarios, antes del 25/12.
  - Si un calendario no tiene horario, la pantalla no tiene que mostrar datos contradictorios: que avise «calendario sin horario».

### SGI-022 · El SRE se llama distinto en pantalla y en la documentación

- **Área:** medición · **Origen:** Capacitación, B5
- **Qué pasa:** en pantalla dice «Respuesta Escalada» y en la documentación «Resolución Efectiva».
- **Qué se pide:** elegir un nombre y usarlo en los dos lados.
- **Pregunta abierta:** ¿cuál es el nombre correcto?

### SGI-023 · Todo el equipo central ve la actividad de cada persona en Reportes

- **Área:** reportes (permisos) · **Origen:** Capacitación, B5
- **Qué pasa:** todo el equipo central ve todos los indicadores, incluida la actividad de cada persona.
- **Es una decisión, no un error:** si está bien así, se cierra. Si no, se limita la actividad por persona a supervisores y Gerencia.
- **Pregunta abierta:** ¿quién tiene que ver la actividad de cada persona?

### SGI-024 · Aviso falso de «Sin conexión» mientras se espera la aprobación del dispositivo

- **Área:** widget de sucursal · **Origen:** Capacitación, C1 (Sucursales)
- **Qué pasa:** mientras la solicitud de alta del dispositivo está pendiente, el widget muestra «Sin conexión» aunque la red funciona. La aprobación igual funciona después, pero la sucursal cree que algo anda mal.
- **Causa técnica (encontrada en la capacitación):** mientras la solicitud está pendiente, el sistema responde `token: null`. El widget espera texto o nada (`z.string().optional()` en `sgi-widget/src/lib/schemas.ts`), no `null`, y toma la respuesta como error. Se arregla aceptando `null` (`.nullable()`).
- **Criterio de aceptación:** mientras se espera la aprobación, el widget dice «Esperando aprobación», no «Sin conexión».

### SGI-025 · «No puedo» rechaza la tarea sin pedir motivo

- **Área:** widget de sucursal · **Origen:** Capacitación, C1
- **Qué pasa:** cuando la sucursal toca «No puedo», la tarea queda Rechazada sin explicación, aunque el propio sistema indica «Rechazala con un motivo».
- **Criterio de aceptación:** «No puedo» exige elegir o escribir un motivo antes de rechazar. El motivo queda en la tarea y lo ve quien la pidió.

### SGI-026 · Altas de dispositivo aprobadas que nunca se conectaron quedan vivas

- **Área:** widget de sucursal (administración de dispositivos) · **Origen:** Capacitación, C1
- **Qué pasa:** si se aprueba un alta y el widget no llega a conectarse (el token se entrega una sola vez), el dispositivo queda «Nunca usado» y sigue aprobado.
- **Qué se pide:** que Soporte vea estas altas y las pueda revocar. Por ejemplo, avisar de las altas aprobadas que siguen sin uso después de 24 h.

### SGI-027 · Textos de pantalla y fichas de rol desactualizados

- **Área:** textos de pantalla y documentación · **Origen:** Capacitación, C2 (Logística), C3 (CX), C4 (Atención al Cliente), C5 (Stock), C6 (Courier / Flex), C7 (Responsable técnico), C8 (Gerencia) y C9 (Administración)
- **Qué pasa:**
  - El panel «Cobertura del depósito 0» dice que se pida la cancelación con «Sin stock — solicitar cancelación a CX». Ese botón ya no existe; el camino real es «Consultar al cliente». El texto está en `monitor-web/src/lib/constants/deposito-0-coverage.ts`.
  - El caso de Mercado Libre dice «Pendiente de la elección del cliente», pero ese proceso no tiene ese paso.
  - La Mesa CX ofrece «Filtrar por decisión del cliente» con estados que ya no se pueden elegir desde la pantalla (ver SGI-032).
  - Las fichas de rol `docs/roles/Bernardo.md` y `docs/roles/Rosa.md` están desactualizadas. La de Bernardo menciona «IE-01, IE-02, IE-05» y el pase a Atención al Cliente.
  - (C4) `docs/roles/AtencionCliente.md` y `docs/roles/README.md` dicen que Atención al Cliente es de solo consulta; en el sistema es operador. Además, AtencionCliente.md lista IE-10/11/12 como propias, dice que la nota del escalamiento no tiene campos (hoy tiene dos obligatorios) y no menciona seguimientos, Clasificar pedido, Consulta sin pedido, Casos generales ni la pestaña de Arrow. El docstring de `scripts/seed_qa_users.py:23` dice que el usuario de ATC se maneja afuera.
  - (C5) `docs/roles/Estefania.md` lista las IE-06 como propias y arma el día alrededor de ellas, y `soporte/_data/roles.ts` declara a Stock dueño de IE (`ieOwners: ['STOCK']`). Hoy ninguna IE es de Stock (ver SGI-040). La Ayuda del sistema dice lo mismo.
  - (C5) La descripción de la mesa de Stock, «Gestión de errores de publicación e inventario», promete más de lo que hoy hace.
  - (Glosario de IE, 15/12) En pantalla, IE-05D se llama «Responsabilidad logística ambigua», pero la regla real es que ningún courier informó nada sobre el envío. Hay que cambiar el nombre para que diga lo que detecta la regla. Ver también SGI-028, que usa ese nombre.
    - **En curso (sesión aparte, 15/12):** la capacitación lanzó la sesión «Corregir texto de IE-05D en la pantalla». La regla real: venció el plazo de retiro, hay guía y ningún courier informó nada. El resto de SGI-027 sigue pendiente.
  - (C6) La Ayuda se contradice sobre couriers:
    - `soporte/_data/formacion.ts` dice que UES, DAC, Flex y PedidosYa están «en modo activo». En práctica figuran «sin integración». Hay que confirmar cómo están en producción.
    - `pantallas.ts` dice que los números de la Mesa Courier quedan en cero «mientras las IE de courier estén apagadas». La causa real es que esas incidencias son de Logística y CX.
    - `procesos.ts` manda a buscar las «Brechas courier» en la Mesa Courier, pero ese cuadro solo está en la Mesa Logística.
  - (C7) Más contradicciones de la Ayuda:
    - `roles.ts`, `pantallas.ts` y `formacion.ts` dicen que las IE-07 no se generan, pero `ies.ts` y la regla marcan IE-07D como activa.
    - `pantallas.ts` dice que Sincronización es solo para administradores, pero Técnico la tiene en el menú (ver SGI-017).
    - `ies.ts` lista IE-09A y IE-09D como incidencias en espera; hoy son eventos del sistema.
  - (C7) `docs/roles/Leo.md` está en parte desactualizado: el identificador del rol y las referencias al código.
  - (C8) La Ayuda dice que la franja «Tu equipo» está arriba de cualquier mesa, pero en la de Gerencia no aparece. También dice que la mesa de Gerencia «resume cada área», pero solo muestra las incidencias abiertas por equipo. `docs/roles/Marcelo.md` describe pestañas de Reportes que ya no existen.
  - (C9) `docs/roles/Fernando.md` dice que Fernando ajusta las Reglas IE, pero son de solo lectura. También dice que la IE-03 es suya y que Contingencia pausa «alertas no críticas», cuando en realidad pausa la búsqueda de todas las incidencias. La Ayuda de Configuración no menciona Interruptores y habla de tres grupos, cuando son cuatro. `docs/05-configuration.md` dice que todo cambio queda registrado, y no es así (ver SGI-055).
  - (C6) `docs/roles/Will.md` está desactualizado. Dice que IE-05 es de Will y que está apagada. También dice que la configuración es de solo lectura, cuando los contactos se editan. No menciona Coordinación courier, los lotes ni los contactos.
- **Criterio de aceptación:** cada texto nombra botones y pasos que existen, y las fichas de rol describen el flujo actual.

### SGI-028 · «Requiere acción» solo muestra severidad Crítica o Alta

- **Área:** Mesa de Logística · **Origen:** Capacitación, C2
- **Qué pasa:** la columna «Requiere acción» muestra solo incidencias de severidad Crítica o Alta. Una abierta de severidad Media, como «Responsabilidad logística ambigua» (IE-05D), no aparece en ninguna columna. Nadie la ve. (Visto en el código, no en pantalla).
- **Criterio de aceptación:** toda incidencia abierta del equipo aparece en alguna columna de la mesa. Las de severidad Media pueden ir más abajo, pero tienen que verse.

### SGI-029 · Acciones de las tarjetas de la Mesa de Logística

- **Área:** Mesa de Logística · **Origen:** Capacitación, C2
- **Qué pasa:**
  - «Resolver» en la tarjeta hace lo mismo que «Ver»: los dos solo abren la incidencia.
  - Las tarjetas «En riesgo» no tienen acciones: hay que abrir el pedido para actuar.
  - No hay botón para contactar al courier: el pase es «Pasar a otro grupo» → Courier.
  - IE-05D e IE-08D no tienen botones propios, solo «Resolver con otro motivo».
- **Qué se pide:** que cada botón haga lo que dice, y que las acciones más usadas estén en la tarjeta («Pasar al courier», resoluciones propias de IE-05D e IE-08D).

### SGI-030 · El número «Depósito 0» también cuenta los rechazos de Encuentra (IE-02A1)

- **Área:** Mesa de Logística · **Origen:** Capacitación, C2
- **Qué pasa:** el contador «Depósito 0» de la mesa suma también los rechazos de Encuentra (IE-02A1). En práctica no hay ninguno, así que no se nota. Según la capacitación (15/12), hoy la IE-02A1 está apagada, así que tampoco se va a notar en producción hasta que se encienda.
- **Pregunta abierta:** ¿es lo que se quiere? Si no, separar los rechazos en su propio número.

### SGI-031 · El panel de cobertura consulta el stock real de Encuentra desde el ambiente de práctica

- **Área:** ambiente de práctica · **Origen:** Capacitación, C2
- **Qué pasa:** el panel «Cobertura del depósito 0» consulta el stock real de Encuentra aunque se use desde el ambiente de práctica.
- **Qué se pide:** que el ambiente de práctica no toque sistemas reales. Que use datos de prueba o deje el panel desactivado.

### SGI-032 · «Casos esperando» quedó inutilizable

- **Área:** casos (Mesa CX) · **Origen:** Capacitación, C3 (CX, segunda línea)
- **Qué pasa:** el commit `9d0af28f` («fix(mesa-cx): IE-aware incident actions and denser case cards», 29/10) sacó los paneles «Decisión del cliente» y «Espera». Desde entonces no hay forma de dejar un caso esperando hasta una fecha. El indicador «Casos esperando» y la columna «Esperando» quedan siempre en 0.
- **Qué se pide:** volver a poder dejar un caso esperando hasta una fecha (en la tarjeta o en el detalle del caso). Si esa función ya no se quiere, sacar el indicador, la columna y el filtro.
- **Pregunta abierta:** ¿CX necesita dejar casos esperando hasta una fecha?

### SGI-033 · El cierre con «Espera» dice que resuelve la incidencia, pero vuelve a Logística

- **Área:** casos (CX) · **Origen:** Capacitación, C3, D1 y D2
- **Qué pasa:** al comunicar un cierre con «Espera», el sistema dice que resuelve la incidencia. En realidad la incidencia vuelve a Logística como «Esperando externo». Después aparece un botón verde «Cerrar caso» que invita a cerrarla igual. La guía del curso dice que no se use mientras el cliente espera.
- **También en D1 y D2:** mientras el caso espera a Encuentra, la ficha muestra el botón verde «Cerrar caso» con el texto «no se pudieron resolver sus incidencias». Parece un error, pero no lo es: a los 3 minutos el caso se cerró solo.
- **Qué se pide:** que el texto diga lo que pasa («La incidencia vuelve a Logística en espera»), y que «Cerrar caso» no se ofrezca, o pida confirmación, mientras el cliente espera.
- **Pregunta abierta:** confirmar el proceso con quien lo define. Mientras el cliente espera, ¿el caso tiene que seguir abierto?

### SGI-034 · Un caso abierto desde la pestaña de Arrow le llega a CX como «Logística lo pasó a CX»

- **Área:** Atención al Cliente / pestaña de Arrow · **Origen:** Capacitación, C4 (Atención al Cliente, primera línea)
- **Qué pasa:** si Atención al Cliente abre un caso desde la pestaña de Arrow, la tarjeta de CX dice «Logística lo pasó a CX». La nota llega bien. Con «Escalar a CX» la tarjeta sí dice bien «Nivel 1 (ATC) lo escaló a CX».
- **Por qué importa:** CX le pregunta a quien no corresponde, y la responsabilidad queda mal registrada (ver SGI-002).
- **Criterio de aceptación:** un caso abierto desde Arrow figura como abierto por Atención al Cliente, con el usuario que lo abrió.

### SGI-035 · Si el pedido ya pasó por CX, la tarjeta muestra la nota vieja

- **Área:** casos (Mesa CX) · **Origen:** Capacitación, C4
- **Qué pasa:** cuando un pedido que ya había pasado por CX se vuelve a escalar, la tarjeta de CX muestra la nota del escalamiento anterior, no la nueva. La nota nueva sí está en la incidencia, pero no en la tarjeta.
- **Criterio de aceptación:** la tarjeta muestra siempre la nota del último escalamiento. Si hay anteriores, se indica, por ejemplo «2.º escalamiento».

### SGI-036 · «Quitar de la mesa» borra el seguimiento sin confirmar ni dejar deshacer

- **Área:** Atención al Cliente (Mesa ATC) · **Origen:** Capacitación, C4
- **Qué pasa:** «Quitar de la mesa (sin resolución)» actúa en el acto. Un clic de más borra el seguimiento.
- **Criterio de aceptación:** pide confirmación o deja deshacer durante unos segundos («Seguimiento quitado · Deshacer»). La acción queda en el historial.

### SGI-037 · «Abrir caso y pasar a CX» no confirma que se creó el caso

- **Área:** Atención al Cliente · **Origen:** Capacitación, C4
- **Qué pasa:** después de «Abrir caso y pasar a CX» no aparece un mensaje de éxito. El formulario pasa a decir «Este pedido ya tiene un caso abierto», y a veces el caso nuevo aparece en «Casos de esta conversación» recién al recargar.
- **Criterio de aceptación:** aparece «Caso #N abierto y pasado a CX» y el caso se ve en la lista sin recargar.

### SGI-038 · Textos sin voseo y código de alerta repetido

- **Área:** textos de pantalla · **Origen:** Capacitación, C4, C5 y C9
- **Qué pasa:**
  - «Marcar la consulta como resuelta» dice «elija «Quitar de la mesa»» (usted).
  - El diálogo «Asignar responsable» dice «Asigna un grupo…» (tercera persona).
  - La marca de la tarjeta repite el código: «IE-02A2 · IE-02A2: Sin depósito asignable».
  - (C9) La misma acción tiene dos nombres: el menú dice «Restablecer contraseña» y el diálogo «Resetear contraseña».
- **Qué se pide:** voseo en todos los textos («elegí», «asigná») y el código una sola vez. Conviene revisar todo el sistema buscando «usted», «elija», «seleccione», «asigne».

### SGI-039 · Al pasar una incidencia a Stock sigue «Asignada a Bernardo»

- **Área:** incidencias (cambio de grupo) · **Origen:** Capacitación, C5 (Stock y catálogo)
- **Qué pasa:** cuando Logística pasa una incidencia a Stock, cambia el grupo pero no se limpia la persona asignada. Estefanía ve en su grupo una incidencia asignada a alguien de Logística.
- **Criterio de aceptación:** al cambiar de grupo, la incidencia queda sin asignar (o asignada a alguien del grupo nuevo) y el cambio queda en el historial. Revisar si pasa lo mismo al pasar entre otros grupos.

### SGI-040 · Ninguna regla le abre incidencias a Stock

- **Área:** Stock y catálogo · **Origen:** Capacitación, C5
- **Qué pasa:**
  - Hoy el sistema no le abre ninguna incidencia a Stock. Las faltas de stock son de Logística.
  - Los errores de catálogo siguen apagados porque todavía no llega la señal del catálogo.
  - A Estefanía solo le llega lo que otro grupo le pasa a mano, así que su mesa está vacía casi siempre y el indicador «Falta stock» queda en 0.
- **Es una decisión:** definir qué tiene que hacer Stock en el SGI.
- **Relacionado:** SGI-060. Aunque alguien le pase una incidencia a Stock a mano, el motor se la devuelve a Logística.
- **Preguntas abiertas:**
  - ¿Alguna incidencia tiene que ser de Stock desde que se abre? Por ejemplo, las IE-06 o las de catálogo cuando llegue la señal.
  - ¿Cuándo llega la señal del catálogo?
  - Mientras tanto, ¿la mesa de Stock tiene sentido o conviene que Estefanía trabaje desde otra?

### SGI-041 · La versión instalada de Next.js tiene una vulnerabilidad de seguridad conocida

- **Área:** seguridad (aplicación web) · **Origen:** Capacitación, C4. Al levantar la web, Next.js avisó la vulnerabilidad. La capacitación no tocó nada.
- **Por qué es P1:** si la versión de producción es la misma, la web expuesta tiene un problema de seguridad conocido.
- **Qué se pide:** ver qué versión corre en producción, qué vulnerabilidad es y si nos afecta. Si nos afecta, actualizar Next.js a una versión corregida y volver a probar.

### SGI-042 · La columna «Último aviso» no muestra el último reclamo de Will

- **Área:** Coordinación courier · **Origen:** Capacitación, C6 (Courier / Flex)
- **Qué pasa:** la columna «Último aviso» muestra lo último que informó el courier (por ejemplo «Sin datos del courier»). Cuando Will manda un lote, la columna no cambia. Por el nombre, cualquiera entiende que es el último aviso de Will.
- **Qué se pide:** separar las dos cosas en dos columnas, con nombres claros:
  - «Último dato del courier»: lo que informó el courier y cuándo.
  - «Último reclamo»: cuándo reclamó Will. Sale del registro de reclamos de SGI-005.
- **Criterio de aceptación:** al mandar un lote o copiar un resumen, «Último reclamo» se actualiza con la fecha.

### SGI-043 · «Subir CSV» sube el archivo sin confirmar

- **Área:** Sincronización · **Origen:** Capacitación, C7 (Responsable técnico)
- **Qué pasa:** el archivo se sube en cuanto se elige, sin confirmar (`handleFileChange` en `app/sync/page.tsx`), y puede abrir y cerrar incidencias. Lo puede usar cualquier operador que llegue a esa pantalla. (Se vio en el código, no se probó en práctica para no alterar los datos).
- **Por qué importa:** un archivo equivocado cambia datos de producción con un clic. Junto con SGI-017, el riesgo lo tiene cualquiera que vea la pantalla.
- **Criterio de aceptación:**
  - Después de elegir el archivo se muestra un resumen: nombre, cantidad de filas y fecha de los datos. Se sube recién con «Confirmar».
  - Solo pueden subir los roles autorizados (ver SGI-017).
  - Cada subida queda en el historial con usuario, fecha y hora, archivo y resultado.

### SGI-044 · Si nunca hubo sincronización, las pantallas dan señales distintas

- **Área:** Sincronización / Torre de Control · **Origen:** Capacitación, C7
- **Qué pasa:** si nunca llegó una sincronización, Sincronización muestra «Sin datos» en gris y no aparece la franja amarilla, que solo sale con el estado «desactualizado». La Torre de Control sí avisa «DATOS ATRASADOS» en naranja.
- **Por qué importa:** la primera tarea del responsable técnico es controlar que los datos estén al día. Si mira Sincronización, no se entera del problema.
- **Criterio de aceptación:** «nunca sincronizó» se trata como el peor caso de «desactualizado». Sincronización muestra la franja de aviso, y las dos pantallas dicen lo mismo.

### SGI-045 · IE-07: no llega a Técnico y no tiene resoluciones propias

- **Área:** incidencias de integración (IE-07) · **Origen:** Capacitación, C7
- **Qué pasa:**
  - Cuando una mesa clasifica un pedido como IE-07, la incidencia queda en el grupo que la clasificó, que tiene que pasarla a Técnico a mano.
  - Salvo IE-07A, la IE-07 no tiene botones propios: solo ofrece «Resolver con otro motivo», con motivos que no corresponden (por ejemplo «Pedido recuperado — stock encontrado»).
- **Criterio de aceptación:**
  - Al clasificar como IE-07, la incidencia pasa sola a Técnico / Integraciones y queda en el historial.
  - Las IE-07 tienen sus propios motivos de resolución.
- **Nota:** el mismo problema de botones que SGI-029 (IE-05D, IE-08D). Conviene revisar todas las IE juntas.

### SGI-046 · Técnico no tiene en el menú Modos operativos ni Interruptores

- **Área:** Técnico (permisos y menú) · **Origen:** Capacitación, C7
- **Qué pasa:** el rol Técnico no ve Modos operativos ni Interruptores en el menú, pero puede abrirlos escribiendo la dirección.
- **Es una decisión:** si Técnico tiene que usarlos, se agregan a su menú. Si no, el sistema también tiene que bloquear la entrada por dirección.
- **Pregunta abierta:** ¿Leo tiene que poder ver o cambiar Modos operativos e Interruptores?

### SGI-047 · Nivel de acceso de Marcelo

- **Área:** Gerencia (permisos) · **Origen:** Capacitación, C8 (Gerencia)
- **Qué pasa:** la Ayuda y `docs/roles/Marcelo.md` dicen que Marcelo es administrador, con Administración y Configuración. El usuario de práctica es operador y no entra a Administración.
- **Es una decisión:** define su menú y lo que dice la guía de Gerencia.
- **Pregunta abierta:** en producción, ¿Marcelo es administrador u operador?

### SGI-048 · La promesa muestra 100 % con la mayoría de las líneas sin medir

- **Área:** medición (promesa de despacho) · **Origen:** Capacitación, C8
- **Qué pasa:**
  - La tarjeta de Resumen dice «20 de 20» (100 %) y no menciona las 57 líneas sin evidencia ni las 28 pendientes. Para verlas hay que bajar a la tabla o abrir el número.
  - En el Tablero, «Sin evidencia: 0 líneas» aparece al lado del 100 % de la semana 50, pero corresponde a la semana en curso (`team-week-promise-card.tsx:58`, `current.noEvidence`). La semana 50 tenía 57.
- **Por qué importa:** Gerencia ve un 100 % que en realidad mide una parte chica de las líneas.
- **Criterio de aceptación:** junto al porcentaje se ve cuántas líneas se midieron sobre el total («20 de 105 medidas»). Cada número del Tablero corresponde a la semana que dice.

### SGI-049 · «Sucursal» significa dos cosas distintas

- **Área:** Reportes / Panel Ejecutivo · **Origen:** Capacitación, C8
- **Qué pasa:** en el Panel Ejecutivo, «Sucursal» suma el depósito central (63 incidencias). En el Tablero, sucursales y depósito central van separados (35 y 28).
- **Criterio de aceptación:** el mismo nombre significa lo mismo en todas las pantallas. Si se suman, la etiqueta dice «Sucursales + depósito central».

### SGI-050 · El Panel Ejecutivo no se actualiza solo ni dice la hora de los datos

- **Área:** Panel Ejecutivo (mesa de Gerencia) · **Origen:** Capacitación, C8
- **Qué pasa:** según el código, la mesa no se actualiza sola. Muestra solo el día, no a qué hora se tomaron los datos.
- **Criterio de aceptación:** se muestra «Datos de las 10:42» y la mesa se actualiza cada pocos minutos, o tiene un botón para actualizarla.

### SGI-051 · El Juego da medallas sin resultados

- **Área:** Juego de sucursales · **Origen:** Capacitación, C8
- **Qué pasa:** en la semana 50, las doce sucursales con SRE tenían 0,0 % y aun así cuatro quedaron en Oro y hubo «La sucursal de la semana».
- **Qué se pide:** un mínimo de resultados para dar medallas y elegir la sucursal de la semana. Si nadie llega, ese premio no se da.

### SGI-052 · No hay exportación ni envío de reportes por correo

- **Área:** Reportes · **Origen:** Capacitación, B5 y C8
- **Qué pasa:** los reportes no se pueden exportar (Excel o CSV) ni mandar por correo de forma periódica.
- **Pregunta abierta:** ¿qué reportes necesita Gerencia fuera del SGI, y con qué frecuencia?

### SGI-053 · No hay cortes de retiro cargados

- **Área:** couriers (configuración de cortes de retiro) · **Origen:** Capacitación, C6 y C9 (Administración)
- **Qué pasa:** no hay ningún corte de retiro cargado. Sin ellos, la IE-05 no controla el depósito ni el courier, y el sistema no detecta cuando un courier no retira.
- **Por qué es P1:** controlar que los couriers retiren es el trabajo principal de Will (ver SGI-005). Si en producción tampoco hay cortes cargados, el SGI no avisa de los levantes que no se cumplieron.
- **Qué se pide:** confirmar si en producción hay cortes cargados. Si no, cargar la hora límite de retiro de cada courier en cada depósito.

### SGI-054 · Un usuario nuevo no está obligado a cambiar la contraseña

- **Área:** usuarios (seguridad) · **Origen:** Capacitación, C9
- **Qué pasa:** el alta no obliga a cambiar la contraseña inicial en el primer ingreso, y la única regla es tener 8 caracteres. La guía lo resuelve restableciéndola después del alta.
- **Criterio de aceptación:** en el primer ingreso, el usuario tiene que elegir una contraseña propia. La contraseña inicial vence si no se usa.

### SGI-055 · Los cambios de configuración no se ven, varios no se registran y se guardan sin confirmar

- **Área:** configuración (auditoría) · **Origen:** Capacitación, C9
- **Qué pasa:**
  - Parámetros, metas, interruptores y cortes de retiro quedan registrados en la base (`config_audit_log`), pero no hay pantalla para verlos.
  - Los cambios de plazos SLA, calendarios, sucursales y usuarios no quedan ni siquiera ahí.
  - El cambio de modo operativo (por ejemplo, pasar a Contingencia) no guarda quién lo hizo.
  - Parámetros y Metas se guardan sin confirmación ni motivo, aunque hay parámetros marcados «Crítico».
  - `docs/05-configuration.md` dice que todo cambio queda registrado. No es así.
- **Qué se pide:** la misma regla que SGI-002: cada cambio de configuración queda registrado con quién, cuándo, valor anterior y valor nuevo, y se puede consultar en una pantalla de historial.
- **Criterio de aceptación:**
  - Todos los cambios de configuración, incluidos el modo operativo, los plazos, los calendarios, las sucursales y los usuarios, quedan en el historial.
  - Hay una pantalla «Historial de cambios» para administradores.
  - Los parámetros «Crítico» piden confirmación y motivo.

### SGI-056 · Desactivar a alguien no avisa si tiene trabajo abierto

- **Área:** usuarios · **Origen:** Capacitación, C9
- **Qué pasa:** según el código, al desactivar un usuario no se avisa si tiene incidencias, tareas o casos asignados, y ese trabajo no se reasigna.
- **Criterio de aceptación:** antes de desactivar, se muestra cuánto trabajo abierto tiene esa persona y se ofrece reasignarlo, o dejarlo sin asignar en su grupo.

### SGI-057 · Apagar Comunicados no oculta los ya enviados

- **Área:** comunicados · **Origen:** Capacitación, C9
- **Qué pasa:** el interruptor dice «apagado, la sección no está disponible», pero en la Bandeja siguen a la vista los comunicados ya enviados. Solo desaparece el botón para mandar uno nuevo.
- **Qué se pide:** que el interruptor haga lo que dice, o cambiar la descripción a lo que hace («apagado, no se pueden mandar comunicados nuevos»).

### SGI-058 · Los avisos amarillos de los diálogos casi no se leen

- **Área:** diálogos (accesibilidad) · **Origen:** Capacitación, C9
- **Qué pasa:** en modo claro, los avisos son texto amarillo sobre fondo amarillo. Justo son avisos importantes: que se corta la sesión y que la contraseña se muestra una sola vez.
- **Criterio de aceptación:** los avisos tienen contraste suficiente para leerse (WCAG AA) en modo claro y en modo oscuro.

### SGI-059 · Desde un pedido en depósito 0 no se le puede mandar una tarea a una sucursal

- **Área:** tareas a sucursal · **Origen:** Capacitación, D1 (taller «Mi día en el SGI»)
- **Qué pasa:** el formulario «Tarea a sucursal» se abre y deja completar todo, pero al enviar dice «Algunos campos tienen valores inválidos» sin decir cuál (el servidor responde 422). La sucursal se toma del depósito del pedido, y el depósito 0 no corresponde a ninguna. El formulario no ofrece elegir la sucursal, aunque el servidor lo admite.
- **Por qué es P1:** justo en los pedidos de depósito 0, Logística necesita preguntarle a una tienda si tiene la unidad. Hoy tiene que hacerlo por teléfono o WhatsApp y dejar una nota, sin seguimiento en el SGI. Las guías de C2b y C5 decían que se podía; la capacitación ya las corrigió.
- **Criterio de aceptación:**
  - Si el pedido no tiene sucursal (depósito 0), el formulario pide elegirla.
  - La tarea llega a la sucursal elegida.
  - Si algún campo es inválido, el error dice cuál.

### SGI-060 · Lo que Logística pasa a Stock vuelve solo a Logística, sin aviso

- **Área:** incidencias (motor de reglas) · **Origen:** Capacitación, D1 (también se vio en C5)
- **Qué pasa:** cuando el motor vuelve a evaluar el pedido, devuelve a Logística la incidencia que se había pasado a Stock, con el motivo `RULE_PRECEDENCE`. El motor solo respeta los pases a CX y a Atención al Cliente (`_RULE_IMMUNE_MANUAL_OWNER_GROUPS`, en `incident_service.py`). Nadie recibe un aviso.
  - La #89 volvió a los 22 minutos (11/12).
  - La #10008 volvió a los 35 minutos (14/12).
- **Por qué importa:** una persona decidió pasarla a Stock y el sistema la deshace en silencio. Stock pierde el caso y Logística lo vuelve a tener sin saber por qué.
- **Es una decisión:** ¿los pases a Stock (y a otros grupos) también tienen que quedar protegidos, igual que los de CX y Atención?
- **Criterio de aceptación:** un pase manual a otro grupo se respeta, o, si el motor lo revierte, avisa al grupo y lo deja en el historial con el motivo.
- **Relacionado:** SGI-039 (al pasar a Stock sigue «Asignada a Bernardo») y SGI-040 (Stock sin incidencias propias).

### SGI-061 · Un pedido cancelado figura «Entregado a tiempo» en la ficha

- **Área:** pedidos (ficha) / medición · **Origen:** Capacitación, D1
- **Qué pasa:** la ficha de un pedido cancelado dice «Entregado a tiempo», aunque nunca se entregó.
- **Por qué importa:** si también cuenta en los reportes, infla la promesa cumplida (ver SGI-048).
- **Qué se pide:**
  - Que la ficha diga «Cancelado».
  - Revisar si los cancelados suman como entregados en los reportes y en la promesa, y si es así, sacarlos.

### SGI-062 · «Cancelada: Pedido cancelado en Encuentra» confunde a Atención al Cliente

- **Área:** Atención al Cliente · **Origen:** Capacitación, D1
- **Qué pasa:** a Atención la consulta le aparece como «Cancelada: Pedido cancelado en Encuentra». Es correcto, pero se puede leer como que no queda nada por hacer, cuando el cliente todavía espera una respuesta.
- **Qué se pide:** que diga «Pedido cancelado en Encuentra: avisale al cliente», o que la consulta siga abierta hasta que Atención le responda.

### SGI-063 · La nota agregada no aparece al volver a la ficha

- **Área:** notas de incidencia · **Origen:** Capacitación, D2 (Evaluación y habilitación)
- **Qué pasa:** después de agregar una nota, el cuadro queda vacío y la nota se guarda más abajo, dentro de «Ver investigación», que aparece cerrado. Es fácil creer que no se guardó y escribirla dos veces: en la prueba pasó.
- **Aclarado al grabar A2:** que la nota no se guardara fue culpa de SGI-066. La cabecera saltó y el clic en «Agregar nota» cayó en otro lado. Al volver a grabar, la nota se guardó bien.
- **Criterio de aceptación:** al agregar una nota aparece «Nota guardada» y la nota se ve enseguida, arriba de la actividad. El cuadro se vacía solo si la nota se guardó.

### SGI-064 · «Pasar a otro grupo» no tiene campo de nota

- **Área:** incidencias (pase de grupo) · **Origen:** Capacitación, A2 (lo vio al grabar el video en pantalla real; la guía decía que el campo existía y ya se corrigió)
- **Qué pasa:** el diálogo de pase pide equipo y motivo, pero no tiene dónde explicar el contexto. Hay que dejar antes una nota en Actividad.
- **Qué se pide:** un campo de nota, opcional, en el diálogo de pase. La nota queda en la actividad de la incidencia y la ve el grupo que la recibe.
- **Relacionado:** SGI-060 (pases a Stock que vuelven solos) y SGI-035 (nota vieja en la tarjeta de CX).

### SGI-065 · El contador de la Bandeja de Técnico da error 403

- **Área:** Técnico (permisos) · **Origen:** Capacitación, D2 (anotado de paso, sin investigar)
- **Qué pasa:** con leo.qa, la consulta del contador de la Bandeja (`tasks/inbox/count?…TECH`) devolvió 403.
- **Se repitió:** volvió a dar 403 dos veces en la grabación completa de los videos (14/12).
- **Qué se pide:** verificar si en producción le pasa lo mismo al rol Técnico. Si es así, corregir el permiso para que el contador de Leo funcione.

### SGI-066 · En incidencias cortas, la cabecera se achica y se agranda sola al bajar

- **Área:** pantalla de incidencia · **Origen:** Capacitación, grabación de los videos paso a paso (A2)
- **Qué pasa:** en una incidencia con poco contenido, al bajar la página la cabecera se achica y se agranda sola varias veces. Al achicarse, la página se acorta y la cabecera vuelve a abrirse, así en bucle. Un clic puede caer en otro lado: en la grabación, un clic en «Agregar nota» falló y la nota no se guardó (ver SGI-063).
- **Causa técnica (de la capacitación):** `useScrolledPast` y su IntersectionObserver en `incident-case-summary.tsx` entran en bucle en páginas cortas. Se reproduce con una ventana de unos 1441×729.
- **Estado:** la sesión de capacitación abrió una sesión aparte para arreglarlo en su propia rama, sin subir todavía.
- **Criterio de aceptación:** en una incidencia corta, la cabecera no cambia de tamaño al bajar y los botones no se mueven.

### SGI-067 · En pantallas bajas, «Nuevo comunicado» deja el botón de enviar cortado

- **Área:** comunicados (diálogo) · **Origen:** Capacitación, grabación de los videos paso a paso (B4)
- **Qué pasa:** con «Elegir sucursales» marcado, el diálogo es más alto que una ventana de 729 píxeles. El botón «Enviar comunicado» queda cortado y no hay forma de bajar hasta él.
- **Causa técnica (de la capacitación):** `ui/dialog.tsx` no tiene altura máxima ni desplazamiento. Afecta a todos los diálogos largos, no solo a este.
- **Estado:** la sesión de capacitación abrió una sesión aparte para arreglarlo en su propia rama, sin subir todavía.
- **Criterio de aceptación:** en 1366×650 y 1441×729, todos los diálogos dejan llegar a su botón principal.

### SGI-068 · «Escalar a CX» aparece en gris en el menú

- **Área:** Atención al Cliente · **Origen:** Capacitación, grabación del video de C4. Se anotó de paso y nadie lo investigó.
- **Qué pasa:** en la grabación de C4, la opción «Escalar a CX» del menú aparecía en gris, como deshabilitada.
- **Qué se pide:** verificar en qué casos se deshabilita. Si es a propósito, que el menú explique por qué (por ejemplo, «Ya tiene un caso abierto en CX»). Si no lo es, corregirlo.
