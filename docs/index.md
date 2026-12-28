<p class="eyebrow">SOMA Engine · Integraciones</p>

# Integraciones SOMA

Cómo llegan a SOMA, de forma automática, los datos de una empresa: los grupos de la API, las
formas de conectarse, qué datos viajan y qué controles se les aplican. El detalle de cada ruta,
campo y código está en la [guía técnica v1](guia/v1.md).
{ .lead }

!!! info "Estado"
    El envío de ventas, inventario, órdenes de producción y órdenes de compra funciona de punta a
    punta en el ambiente de pruebas desde noviembre de 2026, y el de despachos entre ubicaciones
    desde el 28 de diciembre: envío, revisión, aplicación y
    frescura por ubicación.
    Ver [la guía técnica](guia/v1.md#estado) para el detalle por ruta.

## Grupos de API { #grupos }

La API de SOMA se organiza en tres grupos. Los tres usan la misma clave por empresa, el mismo
ambiente de pruebas y las mismas reglas de versión.

| Grupo | Qué hace | Sentido | Estado |
|---|---|---|---|
| **1. Datos operacionales** | Ventas (con su cliente y vendedor, en empresas que planifican por cliente), inventario, órdenes de compra en tránsito, órdenes de producción en curso y despachos entre ubicaciones. Es lo que alimenta el plan de cada semana. [Guía técnica](guia/v1.md) | Tu sistema → SOMA | <span class="st ok">En pruebas</span> |
| **2. Datos maestros** | Productos, fichas por ubicación (costos, precios, tiempos de entrega), unidades, proveedores y clientes (almacén que los atiende, grupo, segmento, región). Se actualizan con cada consulta semanal o cuando tu equipo lo pida, y un producto nuevo llega con su ficha sin esperar una planilla | Tu sistema → SOMA | <span class="st next">En construcción</span> |
| **3. Órdenes sugeridas y aprobadas** | Las órdenes de compra y de producción que SOMA sugiere y tu equipo aprueba en SOMA llegan a tu ERP, listas para emitir, sin volver a teclearlas | SOMA → tu sistema | <span class="st next">En construcción</span> |

!!! note "Escritura en tu sistema (grupo 3)"
    Los grupos 1 y 2 solo leen de tus sistemas. El grupo 3 es el único que escribe, y solo
    lo que una persona aprobó en SOMA. Se acuerda con tu equipo de sistemas cómo llega a tu ERP:
    un endpoint de tu sistema que recibe la orden, o una consulta de tu sistema a SOMA que la
    recoge. Cada orden lleva una referencia de SOMA (`soma_ref`), que vuelve con las órdenes en
    tránsito del grupo 1 para que no se cuente dos veces.

## Formas de conectarse

Los datos automáticos entran a SOMA siempre por la misma puerta: la **API de SOMA**, que es una
sola para todos los clientes y revisa todo lo que llega con las mismas reglas. Lo que cambia es
quién lleva los datos hasta esa puerta.

| | Quién hace el trabajo | Cuándo conviene |
|---|---|---|
| **Conector de SOMA** | SOMA construye y opera un programa que lee tus datos y los envía a la API. Tu equipo solo da un acceso de solo lectura: [endpoints de solo lectura de tu sistema](guia/consulta.md), la base de datos o una carpeta de archivos | Lo habitual. Tu equipo no programa nada |
| **Envío directo** | El equipo de sistemas de tu empresa programa el envío a la API, siguiendo la [guía técnica](guia/v1.md). No hay conector de SOMA en el medio | Tienes equipo de sistemas y prefieres controlar el envío |
| **Planillas** | Tu equipo sube archivos Excel en la plataforma de SOMA | Mientras se pone en marcha la integración, o para datos que cambian poco |

## Cómo funciona el conector

```mermaid
flowchart LR
  subgraph E["Tu empresa"]
    ERP["ERP"]
    BD["Base de datos / POS"]
    XL["Archivos"]
  end
  C["Conector de tu empresa<br/>lee · traduce · revisa · entrega"]
  subgraph S["SOMA"]
    API["API de SOMA /v1"]
    REV["Validación y revisión de datos"]
    PLAN["Pronóstico, reposición y materiales"]
    APR["Órdenes sugeridas<br/>aprobadas por tu equipo"]
  end
  ERP --> C
  BD --> C
  XL --> C
  C -- "1 · Datos operacionales" --> API
  C -. "2 · Datos maestros" .-> API
  API --> REV --> PLAN --> APR
  APR -. "3 · Órdenes aprobadas" .-> C
  C -. "escribe la orden" .-> ERP
```

Línea continua: en pruebas. Línea punteada: en construcción. Los números son los
[grupos de API](#grupos).

**Tus sistemas** siguen siendo la fuente de verdad. Para los datos, SOMA solo lee, con un
usuario de solo lectura; nada cambia en ellos. La única escritura es la del
[grupo 3](#grupos), cuando se active, y solo con órdenes aprobadas por tu equipo.

**El conector** es lo único que conoce tu sistema y lo traduce al formato de SOMA: unidades,
formatos numéricos, códigos propios. Comprueba que leyó todo antes de enviar. Los datos maestros
(grupo 2) viajan por el mismo camino que los operacionales, con la consulta semanal o cuando tu
equipo lo pida. En sentido contrario (grupo 3), el conector lleva a tu ERP las órdenes que tu
equipo aprobó en SOMA, traducidas al formato de tu sistema; también puede ser tu sistema el que
las consulte en SOMA. Si tu equipo elige el envío directo, su programa cumple este mismo papel.

**La API de SOMA** es una sola para todos los clientes. Revisa cada envío, avisa lo que no
cuadra y guarda solo lo que cambió.

## Qué datos viajan

Solo lo que la planificación necesita:

- **Ventas**: por día, ubicación y producto, con las devoluciones aparte.
- **Ventas por cliente**, en empresas que planifican por cliente: el cliente y el vendedor de cada
  línea. Con ellas SOMA reparte el pronóstico de cada almacén entre sus clientes. Ver
  [ventas por cliente](guia/v1.md#ventas-por-cliente).
- **Cantidades** en la unidad en que se planifica y, si tu empresa la lleva, también en galones
  o kilos.
- **Inventario**: lo disponible en cada ubicación a la fecha de corte.
- **Compras en tránsito**: lo pedido que todavía no llega, y cuándo llega.
- **Producción en curso**: lo que está en planta y cuándo termina.

No viajan órdenes en borrador o anuladas, ni datos personales: si se envía el cliente, es el
código y el nombre de la empresa o comercio al que vendes. Los valores van en dólares y sin IVA.

## Calidad de datos { #calidad }

SOMA valida cada lote antes de aplicarlo. Una línea con error se aparta y el resto del lote
entra; un problema del lote completo lo **rechaza** (SOMA conserva los datos anteriores) o lo
**retiene** hasta que una persona de la empresa lo revise y lo libere o lo descarte. Estados y
reglas: [Validación y estados](guia/v1.md#validacion-y-estados).

| Control | Qué hace SOMA | Código | Detalle |
|---|---|---|---|
| Línea con un error (fecha inválida, cantidad negativa, unidad sin conversión, campo desconocido) | La aparta en cuarentena con su motivo; el resto entra | Uno por motivo | [Errores de línea](errores.md#errores-de-linea-cuarentena) |
| Cuarentena por encima del 1% del lote | Rechaza el lote | `batch_quarantine_exceeded` | [Errores de lote](errores.md#errores-de-lote) |
| Llegaron más o menos líneas de las declaradas, en total o por ubicación | Rechaza el lote | `batch_count_mismatch` | [Abrir el lote](guia/v1.md#1-abrir-el-lote) |
| Una línea fuera del rango de fechas o de las ubicaciones declaradas | Rechaza el lote | `batch_scope_violation` | [Alcance y completitud](guia/v1.md#alcance-y-completitud) |
| Una ubicación declarada sin líneas de inventario u órdenes | Rechaza el lote, salvo que venga en `empty_locations` | `location_declared_without_lines` | [Alcance y completitud](guia/v1.md#alcance-y-completitud) |
| Un lote extraído antes que el último aplicado | Rechaza el lote | `batch_stale` | [Errores de lote](errores.md#errores-de-lote) |
| El lote borraría más del 2% de las filas o del 0,5% del valor de su alcance | Lo retiene con el detalle de lo que borraría | `deletion_guard_tripped` | [Validación y estados](guia/v1.md#validacion-y-estados) |
| Una semana de ventas trae menos del 15% de lo esperado | Lo retiene | `volume_anomaly` | [Validación y estados](guia/v1.md#validacion-y-estados) |
| El primer lote de la API sobre datos cargados por archivo | Lo retiene para comparar las cifras | `first_batch_review` | [Alcance y completitud](guia/v1.md#alcance-y-completitud) |
| Una ubicación que SOMA no conoce | Lo retiene; no corre ningún plan de la empresa hasta definirla | `unknown_location` | [Errores de lote](errores.md#errores-de-lote) |
| Un producto que SOMA no conoce | La línea entra y se informa | `unmatched.skus` | [Validación y estados](guia/v1.md#validacion-y-estados) |
| La misma orden dos veces en un lote | La segunda va a cuarentena | `duplicate_key` | [Grano](guia/v1.md#grano-cuando-dos-lineas-son-la-misma) |
| Un envío repetido por un reintento | No duplica nada | — | [Reintentos](guia/v1.md#reintentos) |
| Una ubicación que dejó de enviar | La marca atrasada por fuente y ubicación | `late`, `stale`, `missing` | [Frescura de los datos](guia/v1.md#frescura-de-los-datos-v1data-health) |

Los valores (1%, 2%, 0,5%, 15%) son los iniciales y se ajustan por empresa.

**Lo que SOMA no puede comprobar** lo comprueba el conector antes de enviar: que leyó la fuente
completa y que la fuente ya tiene el período al día. Dentro del alcance declarado, lo que no
viene cuenta como cero. Ver [Alcance y completitud](guia/v1.md#alcance-y-completitud).

## Puesta en marcha

1. **Acceso de solo lectura** (tu equipo): a la fuente de datos (API, base de datos o
   exportación), desde una dirección que tu red pueda autorizar.
2. **Conector en el ambiente de pruebas** (SOMA): se construye y se prueba con una clave de
   pruebas, sin tocar tu plan real.
3. **Comparar las cifras** (juntos): las primeras semanas se comparan contra lo que tu equipo ya
   conoce: unidades, valores y devoluciones.
4. **Carga semanal** (automática): con las cifras validadas, el conector pasa a producción y
   corre solo.

## Continuidad y seguridad

- **Versiones con aviso.** Un cambio que obligue a ajustar el conector sale como versión nueva, y
  la anterior sigue funcionando al menos seis meses.
- **Una clave por empresa**, con permisos solo para los datos que envía. SOMA guarda una huella
  de la clave, nunca la clave.
- **Pruebas y producción separadas.** Cada ambiente tiene su propia clave. Nada de lo que se
  prueba toca el plan real.
- **Nada se pierde en una pausa.** Si SOMA no puede recibir por unos minutos, el conector espera y
  reintenta. Los envíos repetidos no duplican datos.

## Qué necesitamos de tu equipo

- Un acceso de solo lectura a la fuente de datos.
- Una dirección alcanzable con cifrado (HTTPS o VPN). Si tu red autoriza por IP, SOMA te da las
  direcciones fijas desde las que se conecta.
- Una persona de contacto para validar las cifras de las primeras semanas.
