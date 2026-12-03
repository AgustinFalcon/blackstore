# BlackStore: guía para agentes

Repositorio SDD del POS presencial. Un comercio, una VM, una PostgreSQL **propia** (no la de StoreCore) y un runtime aparte. No implementar shared tenancy, `store_id` ni TenantFilter.

Leer `sdd/STATUS.md`, `sdd/PROJECT.md`, `sdd/PATTERNS.md` y el WIP activo antes de actuar.

## Gobernanza portable

Estas obligaciones aplican con cualquier agente, aunque no cargue reglas `.mdc`. Las reglas enlazadas detallan la evidencia exigida; el WIP aprobado define el alcance y ninguna regla concede GO ni activa integraciones.

- **Migraciones:** SQL publicado es inmutable en bytes, nombre y versión. Sólo migraciones forward con versión coordinada en el SDD aprobado de BlackStore; verificar instalación limpia, upgrade con datos, Flyway y permisos bajo roles reales. No reparar checksums para ocultar cambios. [Detalle](.cursor/rules/migrations.mdc).
- **Dominio cerrado:** cada conjunto finito es enum/clase sellada en Kotlin o clase TypeScript con constructor privado, casos estáticos y un único `fromWire` en el borde. `Unknown` no concede autoridad; etiqueta y regla viven en el tipo. Vista, store y test usan el tipo; cada paso del flujo es un objeto con una responsabilidad y el dominio no importa HTTP, framework ni UI. [Detalle](.cursor/rules/closed-domain.mdc).
- **PR y evidencia:** dos reviews independientes GPT-6.1 Sol / medium sobre head/base exactos antes del merge; registrar identidad solicitada sin inventar identidad runtime. Separar validación local, fixture, backend real, CI del PR y postmerge; cambios/rebase requieren revisión actualizada. No confundir metadata o tests omitidos con gates aprobados. [Detalle](.cursor/rules/pr-evidence.mdc).
- **Seguridad:** identidad staff, CSRF/origen, permisos y ownership se validan en backend; el browser limpia datos privados y descarta respuestas de autoridad vieja. DB, usuarios y credenciales de BlackStore son propios; se preservan ledger/outbox, redacción y gates del conector. [Detalle](.cursor/rules/security.mdc).

Son requisitos para cambios nuevos, no una certificación retroactiva de todo el runtime. Una brecha existente se registra y se corrige mediante su corte SDD; no se declara resuelta por agregar documentación.

## Relación con StoreCore

StoreCore es dueño de catálogo, precios autorizados, costos autorizados y stock.
Contrato canónico (WIP, no approved):
`../StoreCore/sdd/wip/20260921-storecore-pos-integration-contract-v1/2-technical/api/blackstore-integration.openapi.yaml`
Path: `/blackstore-integration/v1` (reserve/commit/release/GET/reconcile).

WIP histórico `20260921-blackstore-pos-core` (ISSUE/REVERSAL) está **superseded**. `pos-sales-ingestion` está superseded.

BlackStore es dueño de ticket, caja, gastos, arqueos y reportes. Nunca copia el ticket a StoreCore. Nunca accede a la DB de StoreCore.

## Reglas críticas

- USER de BlackStore no es CUSTOMER de StoreCore.
- Persistir intención + cuádruple `(client_instance_id, device_id, sale_id, operation_id)` + outbox **antes** del HTTP.
- Timeout → GET misma cuádruple.
- `INSUFFICIENT_STOCK` / `CATALOG_VERSION_STALE` / `VALIDATION` → nuevo `X-Operation-Id`, mismo `X-Sale-Id`.
- `CONFLICT` → re-POST misma cuádruple.
- `IDEMPOTENCY_PAYLOAD_MISMATCH` / `EXPIRED` → conservar evidencia; nueva venta = nuevo ID.
- Sin oversell ni perforación de safety stock. `availableQuantity` es stock vendible.
- No ventas ocultas, doble libro ni bypass fiscal.
- Credencial StoreCore: referencia opaca. Conector real bloqueado hasta evidencia StoreCore `TASK-PIC-001..008`, digest/version canónico bloqueado y Sol GO del contrato v1 **y** de `20260921-storecore-connector-adapter`.
- Preservar cambios locales; no desplegar, secretos reales, tags ni publicación.

## Flujo multiagente

1. Sol revisa y propone gates.
2. Terra actualiza specs, plan, trazabilidad y docs.
3. Sol declara GO/NO-GO.
4. Luna implementa únicamente tareas con GO.
