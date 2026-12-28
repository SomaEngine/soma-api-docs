# Changelog

Cada cambio del contrato de la API de SOMA, con su fecha y su tipo:

- **Compatible**: agrega algo sin romper a quien ya integró. Sigue en la misma versión mayor.
- **Mayor**: rompe algo y sale como una versión nueva (`/v2`). La anterior sigue funcionando al
  menos seis meses.

Cada versión tiene su [release](https://github.com/SomaEngine/soma-api-docs/releases) con estas
mismas notas.

## v1.0.0-draft · 2026-12-28

**Despachos entre ubicaciones** · compatible

- Entidad nueva `transfer_orders`: lo que va en camino del centro de distribución a una tienda, entre
  tiendas o entre almacenes. Alcance de clave nuevo: `ingest:transfer_orders`. Ver
  [la guía](guia/v1.md#despachos).
- SOMA los recibe y los guarda. El plan de reposición todavía no los descuenta.
- Guía de integración por consulta: endpoint `/soma/transfer_orders`.

**Nombre y clase del artículo** · compatible · desde el 16 de diciembre

- `product_name` e `item_class` (`final`, `intermediate`, `material`) opcionales en todas las líneas.

**Empresa inactiva** · compatible · desde el 30 de noviembre

- Código `company_inactive` (403): la clave es válida, pero la empresa está inactiva en SOMA. El
  conector debe parar y avisar, sin reintentar.

## v1.0.0-draft · 2026-11-27

**Ventas por cliente** · solo documentación

- Qué hace SOMA con el cliente: reparte el pronóstico de cada almacén entre sus clientes según la
  venta de las últimas 52 semanas (antes decía "en preparación").
- `unmatched.customers` y `unmatched.lines_without_customer` documentados.
- El maestro de clientes (almacén, grupo, segmento, región) en el grupo de datos maestros.
- Integración por consulta: el endpoint de ventas incluye cliente y vendedor si se tienen.

**Portada sin texto comercial** · solo documentación

- Se quitan el subtítulo comercial y la sección "Qué gana tu empresa".
- "Calidad de datos" pasa a una tabla con cada control, lo que hace SOMA, su código y el enlace a
  la sección de la guía donde se especifica.

**Grupos de API** · solo documentación

- La portada muestra los tres grupos de la API: datos operacionales (en pruebas), datos maestros
  y órdenes sugeridas y aprobadas hacia el ERP (los dos en construcción).

**Órdenes de compra en pruebas** · compatible

- Los lotes de órdenes de compra (`purchase_orders`) funcionan en el ambiente de pruebas: envío,
  `dry-run`, `commit`, revisión. Antes la ruta respondía `501`.
- `quantity_pending` acepta `0`: la línea se descarta sin error y se cuenta en
  `lines_discarded`, igual que en las órdenes de producción.
- Un `supplier_code` que no está en el maestro de proveedores se guarda igual y se cuenta en
  `unmatched.suppliers`.
- Guía de integración por consulta: qué va en el endpoint de órdenes de compra.

## v1.0.0-draft · 2026-11-20

**Guía**

- Integración por consulta: lo que publica la empresa se llama ahora **endpoints de su sistema**, y
  se aclara que en las dos formas de integración hay una sola API, la de SOMA.

## v1.0.0-draft · 2026-11-18

**Compatible (se agrega al contrato)**

Campos opcionales nuevos, disponibles en el ambiente de pruebas. Quien ya integró no tiene que
cambiar nada.

- **Unidad secundaria** en ventas, inventario y órdenes de producción: `secondary_quantity` y
  `secondary_uom`, para empresas que llevan cada cantidad también en galones o kilos.
- **Ventas por cliente**: `customer_code`, `customer_name`, `seller_code` y `seller_name`. El
  cliente forma parte de la clave de la línea; el vendedor no.
- **Devoluciones**: `original_document_ref`, la factura de la venta que se devuelve.
- **Órdenes de producción**: `quantity_pending` acepta 0 y esa línea se descarta sin error.
  `status` pasa a opcional (sin estado = `in_progress`).
- **Estado del lote**: `lines_discarded` cuenta las líneas descartadas sin error. En empresas que
  analizan por cliente, `unmatched` suma `customers` (clientes sin ficha) y
  `lines_without_customer`.

**Disponible en el ambiente de pruebas**

- Inventario y órdenes de producción: abrir, partes, `dry-run`, `commit` y los atajos
  `POST /v1/ingest/inventory` y `POST /v1/ingest/production_orders`.

**Guía**

- Nueva página: [integración por consulta](guia/consulta.md). El conector de SOMA consulta los
  datos que expone el sistema de la empresa, con IPs fijas y token. En preparación.
- Inventario: `exp_date` es lo que usa la planificación; `lot` sirve para filtrar.

## v1.0.0-draft · 2026-11-10

**Disponible en el ambiente de pruebas (ventas)**

- Confirmar el lote (`POST /v1/ingest/batches/{id}/commit`, `202`): aplica solo la diferencia en
  segundo plano, de a un lote por empresa y entidad, y espera si la empresa tiene un cálculo de
  plan en curso.
- Atajo de una llamada para lotes chicos (`POST /v1/ingest/sales`).
- `GET /v1/data-health`: frescura por fuente y ubicación (`fresh`, `late`, `stale`, `missing`) y
  si los cálculos del plan están bloqueados.
- Retención por volumen anómalo (`volume_anomaly`): una semana completa bajo el 15% de lo esperado.

**Compatible (se agrega al contrato)**

- Código `service_unavailable` (`503`, con `Retry-After`) cuando la base de SOMA no acepta
  escrituras por un momento. Antes era un `500` genérico. Todas las rutas de v1 lo documentan.
- Código `batch_discarded`: un lote retenido que se descartó en la revisión de datos o que
  reemplazó un lote más nuevo.

**Guía**

- Nuevas secciones: frescura de los datos, reintentos y carga inicial en lotes de varias semanas.
- Certificación: el conector comprueba que la fuente ya cubre cada período que envía, no solo que
  la leyó completa.

## v1.0.0-draft · 2026-11-04

Primer borrador público del contrato v1. Puede recibir ajustes hasta `1.0.0`.

**Disponible en el ambiente de pruebas (ventas)**

- Clave de API por empresa y ambiente (`soma_test_…` / `soma_live_…`), con alcances por entidad.
- `GET /v1/meta`: ubicaciones, conversiones de unidad, unidad de período y base del valor.
- Lote en partes: abrir (`POST /v1/ingest/batches`), enviar partes (`…/parts`), probar sin aplicar
  (`…/dry-run`), consultar (`GET /v1/ingest/batches/{id}`) e historial (`GET /v1/ingest/batches`).
- `dry-run` con la diferencia contra lo que SOMA tiene (nuevas, modificadas, borradas, sin
  cambio), todos los problemas encontrados y los códigos sin ficha.

**Publicado en el contrato, todavía no disponible**

- Confirmar el lote (`…/commit`) y el atajo de una llamada (`POST /v1/ingest/{entidad}`).
- `GET /v1/data-health`.
- Lotes de inventario, órdenes de compra y órdenes de producción.

**Reglas del contrato**

- Dentro del alcance declarado, lo que no viene cuenta como cero.
- Idempotencia por `batch_id` y `part_number`; `extracted_at` con zona horaria; conteos
  declarados (`expected_lines`, `partition_counts`).
- Valores en USD y sin IVA. Bruto o neto lo fija la empresa una vez.
- Unidad base por SKU; `uom` opcional con conversión.
- Errores `application/problem+json` con códigos estables. Retención del primer lote sobre datos
  cargados por archivo (`first_batch_review`) y de lotes con ubicaciones desconocidas
  (`unknown_location`).
