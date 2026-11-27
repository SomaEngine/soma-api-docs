<p class="eyebrow">SOMA Engine · Integraciones</p>

# Integraciones SOMA

**Tus datos llegan a SOMA solos, cada semana, y llegan bien.**
{ .lead }

Un conector hecho para tu empresa lee tus sistemas y le entrega a SOMA ventas, inventario y
órdenes. Tu equipo deja de preparar archivos, y el plan de cada semana se calcula con los datos
de esa semana.

!!! info "Estado"
    El envío de ventas, inventario, órdenes de producción y órdenes de compra funciona de punta a
    punta en el ambiente de pruebas desde noviembre de 2026: envío, revisión, aplicación y
    frescura por ubicación.
    Ver [la guía técnica](guia/v1.md#estado) para el detalle por ruta.

## Grupos de API { #grupos }

La API de SOMA se organiza en tres grupos. Los tres usan la misma clave por empresa, el mismo
ambiente de pruebas y las mismas reglas de versión.

| Grupo | Qué hace | Sentido | Estado |
|---|---|---|---|
| **1. Datos operacionales** | Ventas, inventario, órdenes de compra en tránsito y órdenes de producción en curso. Es lo que alimenta el plan de cada semana. [Guía técnica](guia/v1.md) | Tu sistema → SOMA | <span class="st ok">En pruebas</span> |
| **2. Datos maestros** | Productos, fichas por ubicación (costos, precios, tiempos de entrega), unidades, clientes y proveedores. Se actualizan con cada consulta semanal o cuando tu equipo lo pida, y un producto nuevo llega con su ficha sin esperar una planilla | Tu sistema → SOMA | <span class="st next">En construcción</span> |
| **3. Órdenes sugeridas y aprobadas** | Las órdenes de compra y de producción que SOMA sugiere y tu equipo aprueba en SOMA llegan a tu ERP, listas para emitir, sin volver a teclearlas | SOMA → tu sistema | <span class="st next">En construcción</span> |

!!! note "Escritura en tu sistema (grupo 3)"
    Los grupos 1 y 2 solo leen de tus sistemas. El grupo 3 es el único que escribe, y solo
    lo que una persona aprobó en SOMA. Se acuerda con tu equipo de sistemas cómo llega a tu ERP:
    un endpoint de tu sistema que recibe la orden, o una consulta de tu sistema a SOMA que la
    recoge. Cada orden lleva una referencia de SOMA (`soma_ref`), que vuelve con las órdenes en
    tránsito del grupo 1 para que no se cuente dos veces.

## Qué gana tu empresa

| | |
|---|---|
| **Sin archivos que preparar** | Nadie arma ni envía planillas. La carga corre sola, con la frecuencia que se acuerde. |
| **Plan con datos al día** | Pronóstico y reposición se calculan sobre la última semana cerrada, no sobre la planilla del mes pasado. |
| **Errores visibles a tiempo** | Lo que no cuadra se detecta al llegar y se muestra a tu equipo antes de que entre al plan. |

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
  C["Conector de tu empresa<br/>lee · traduce · revisa"]
  subgraph S["SOMA"]
    API["API de SOMA /v1"]
    REV["Validación y revisión de datos"]
    PLAN["Pronóstico y reposición"]
  end
  ERP --> C
  BD --> C
  XL --> C
  C -- "lotes, cifrado" --> API --> REV --> PLAN
```

**Tus sistemas** siguen siendo la fuente de verdad. Para los datos, SOMA solo lee, con un
usuario de solo lectura; nada cambia en ellos. La única escritura es la del
[grupo 3](#grupos), cuando se active, y solo con órdenes aprobadas por tu equipo.

**El conector** es lo único que conoce tu sistema y lo traduce al formato de SOMA: unidades,
formatos numéricos, códigos propios. Comprueba que leyó todo antes de enviar. Si tu equipo elige
el envío directo, su programa cumple este mismo papel.

**La API de SOMA** es una sola para todos los clientes. Revisa cada envío, avisa lo que no
cuadra y guarda solo lo que cambió.

## Qué datos viajan

Solo lo que la planificación necesita:

- **Ventas**: por día, ubicación y producto, con las devoluciones aparte. Opcionalmente, por
  cliente y vendedor.
- **Cantidades** en la unidad en que se planifica y, si tu empresa la lleva, también en galones
  o kilos.
- **Inventario**: lo disponible en cada ubicación a la fecha de corte.
- **Compras en tránsito**: lo pedido que todavía no llega, y cuándo llega.
- **Producción en curso**: lo que está en planta y cuándo termina.

No viajan órdenes en borrador o anuladas, ni datos personales: si se envía el cliente, es el
código y el nombre de la empresa o comercio al que vendes. Los valores van en dólares y sin IVA.

## Calidad de datos

Un dato malo no detiene la carga, y un dato dudoso no llega al plan sin que alguien lo vea.

- **Lo malo se aparta, lo demás entra.** Una línea con un error queda apartada con su motivo.
  Si son demasiadas, SOMA rechaza el envío completo y conserva los datos anteriores.
- **Nada se borra por accidente.** Si un envío quitaría más datos de lo normal, por ejemplo
  porque el conector no pudo leer todo, queda retenido para revisión.
- **Ubicaciones y productos nuevos, a la vista.** Un producto nuevo entra y espera su ficha. Una
  ubicación nueva detiene la planificación hasta que tu equipo la defina, para que el plan no
  salga corto.
- **El primer envío se compara.** Si tu empresa ya cargaba datos por archivo, el primer envío
  automático espera a que tu equipo compare las cifras y lo apruebe.
- **Solo datos al día.** El conector comprueba que tu sistema ya tiene el período completo antes de
  enviarlo. Una semana a medias no se confunde con una semana sin ventas.
- **Si llega mucho menos de lo normal, se detiene.** Un envío con una fracción de la venta
  esperada queda retenido para revisión.
- **Cada ubicación, con su fecha.** SOMA muestra hasta cuándo tiene datos de cada ubicación y
  avisa la que se atrasa.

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
