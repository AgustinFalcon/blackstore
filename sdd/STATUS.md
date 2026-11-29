# Estado canónico del SDD — BlackStore

## Master vigente — cierre showcase reconciliado 2026-11-29

Base remota comprobada: `origin/master b23902e43e2c866e20959bd88f26748f7d2be192`.
PR [#72](https://github.com/AgustinFalcon/blackstore/pull/72) integró la demo
ferretera con head `019e6087a6768d7c09ff29d06999ccb138fe4e13` y merge
`cf61c25a25e0e50e9bc7bf054fed387dc09c3965`. Verify del head final
[45001319162](https://github.com/AgustinFalcon/blackstore/actions/runs/45001319162)
terminó 4/4 PASS (`backend`, `frontend`, `frontend-browser`, `dct-browser`).
PR [#73](https://github.com/AgustinFalcon/blackstore/pull/73), head `074247a0`,
quedó integrado como `b23902e43e2c866e20959bd88f26748f7d2be192`: ajusta la
aserción browser para aceptar el fallback local de imagen. No se dispone en
este cierre de evidencia CI post-merge para #72 ni #73; no se les atribuye PASS.

El alcance showcase está completo en el modo demo en memoria. Este cierre
documental no ejecuta ni revalida runtime. Prevalece sobre las cabeceras
históricas siguientes y sobre sus referencias locales a master o PRs abiertos.
La aceptación local DCT/CLR/POSC/ODR y presentación fue absorbida por #51–#61;
sus tareas históricas superseded no vuelven a ser pendientes de implementación.

Los pendientes reales siguen siendo piloto companion, aprobación del contrato
canónico y del adapter live, credenciales por referencia y homologaciones
externas. No se declaran aprobados por la demo ni por CI. Fixture/fail-closed
continúa predeterminado. La integración operativa StoreCore↔BlackStore queda
exclusivamente para `release/1.0`, después de los gates aprobados de facturación
y Correo Argentino; sin activación, canary, deploy, tag ni publicación.

## Master vigente y reconciliación documental integrada — 2026-11-16

`master ad411c2e36fa5702e0ea2a855858b45141f159ba` integra el PR #70,
head documental `782d6b6a3b8ef445a3bcecc447078cbf0631abd5`. Su Verify exact-head
`43556963006` dejó verdes `backend`, `frontend`, `frontend-browser` y
`dct-browser`; el Verify post-merge de `master` `43559052445` también terminó
verde.

Este cierre reconcilia los WIP históricos absorbidos por PRs posteriores. No
agrega ni revalida runtime sobre el merge #70 y no habilita StoreCore live,
proveedores de pago, ARCA, Correo Argentino, deploy, homologación ni
`release/1.0`. El adapter predeterminado continúa siendo fixture/fail-closed.

Las secciones siguientes conservan la cronología de cada corte. Cuando una de
ellas describa CLR, DCT, POSC, identidad, runtime o fixtures como pendientes,
prevalecen este bloque, el cierre productivo de PR #61 y las correcciones
posteriores #66–#70.

## Master vigente y proyección autoritativa de pagos — 2026-11-14

`master 4da1775dcc707a20bae074937d471e3d3b4d7915` integra PR #69. El POS
espera una proyección autoritativa y acotada después de confirmar un cobro:
acepta sólo el saldo esperado, reconsulta únicamente la lectura exactamente
stale y falla cerrado ante cualquier otro delta. Angular y dependencias de
build quedaron además actualizados por el mismo corte.

Verify del PR #69 (`43376580181`) y Verify post-merge (`43377869294`)
terminaron verdes en `backend`, `frontend`, `frontend-browser` y
`dct-browser`. La evidencia local registrada en el SDD conserva 435/435 tests
Karma, 52/52 demo, 10/10 ODR y 18/18 DCT sobre PostgreSQL 16, JAR y Angular.

La auditoría coordinada de pendientes no encontró un faltante local P0/P1 de
Fase 1. ODR y el cierre de presentación ya fueron absorbidos por PR #57–#61;
los WIP históricos se reconcilian como integrados/supersedidos y no como
trabajo runtime pendiente.

StoreCore live, proveedor de pago real, fiscal/ARCA, Correo Argentino, deploy,
homologación y `release/1.0` siguen fuera de este corte. Fixture continúa como
adapter predeterminado y ningún secreto se incorpora al repositorio.

## Master vigente y evidencia temporal durable — 2026-11-12

`master 3c68c022de0e871eec1a2a99d2b455a6c53d58fd` integra PR #67. Ventas y
pagos exponen sus instantes persistidos desde PostgreSQL en `/ventas`, detalle
operativo y comprobante. El borde Angular traduce una sola vez mediante el tipo
cerrado `RecordedInstant`; evidencia ausente o inconsistente se presenta
`Unknown`/`No disponible` y no bloquea lectura, recovery ni mutaciones.

Dos reviews independientes GPT-6.1 Sol aprobaron el head exacto `db2851f` sin
P0–P3. Verify #124 del PR #67 (`43331861053`) y Verify post-merge #125
(`43333400250`) dejaron verdes `backend`, `frontend`, `frontend-browser` y
`dct-browser`. Este bloque prevalece sobre referencias que indiquen pendiente el
cierre de evidencia temporal.

StoreCore live, fiscal/ARCA, proveedores de pago, deploy, `release/1.0` y
homologación permanecen fuera de alcance y no se acreditan por este merge.

## Histórico — cache durable fail-closed — 2026-11-12

`master 1f16522e78e7f7f04374ae1b58bcb2b92fa24e94` integra PR #66. El último
snapshot válido recibido por el modo opt-in `loopback` puede sobrevivir un
reinicio con procedencia cerrada `STORECORE_CACHE`; rechazo remoto, evidencia
inválida o cache vencido fallan cerrados. Fixture sigue predeterminado y no se
activaron StoreCore live, credenciales, canary, fiscal ni homologación.

La ronda final GPT-6.1 Sol Bug/Producto y Seguridad/Arquitectura aprobó sin
P0–P3; backend, frontend, frontend-browser y DCT alojados quedaron verdes. Este
bloque prevalece sobre referencias anteriores a PR #66 o que lo indiquen
pendiente.

## Master vigente y selección durable de operaciones — 2026-11-11

`master 367121871cc114ad214e236e499b2cb3683ca5b2` integra PR #63 y el
close-out documental PR #64. La selección durable de una operación de venta
quedó archivada en
`sdd/features/20261109-blackstore-sales-operation-selection/`: la UI no infiere
silenciosamente una operación ambigua y conserva autoridad cerrada del backend.

Verify post-merge de `master` `42728119683` terminó verde. Al iniciar esta
reconciliación no existían PRs abiertos; actualmente sólo está abierto el PR
documental #65 de esta misma reconciliación, sin PRs funcionales pendientes del
core local. Este bloque prevalece sobre las secciones históricas que todavía
describen POSC, CLR, DCT, ODR o paridad de superficies como pendientes.

La autoridad de catálogo, precio y stock continúa en StoreCore y el adapter
predeterminado permanece fixture/fail-closed. StoreCore live, fiscal/ARCA,
Correo Argentino, QR/proveedores, homologación, deploy y `release/1.0` no están
acreditados por este cierre.

## Master vigente y corte de paridad productiva — 2026-11-09

`master 40c2880` integra PR #53–#61. La [paridad de datos de superficies productivas](features/20261109-blackstore-productive-surface-data-parity/meta.md) se cerró en PR #61; Verify exact-head #109 (`42581477663`) dejó verdes frontend, frontend-browser, backend y DCT, y las reviews finales Bug/Security/UX-Producto aprobaron sin P0–P3. Este bloque prevalece sobre toda sección histórica posterior que aún describa POSC, ODR, presentación, caja/reportes o DCT como pendientes.

La demo comercial sigue siendo fixture en memoria. En el POS, identidad/caja/ventas/ledger son autoridad BlackStore con PostgreSQL; catálogo/precio/stock siguen bajo StoreCore y el adapter por defecto permanece fixture. StoreCore live, fiscal, QR/proveedores, homologación, deploy y `release/1.0` continúan bloqueados. Una procedencia histórica no persistida se muestra `Unknown`, nunca se infiere desde el catálogo actual.

## Histórico — corte de cierre frontend integrado — 2026-11-06

`master 7382616` integra PR #57 ODR y PR #56 POSC-E. El corte activo es [cierre de presentación frontend](wip/20261106-blackstore-frontend-presentation-closure/meta.md): demo comercial con mocks más profesionalización de lecturas POS existentes. Storefront comprador, proveedores reales, StoreCore live, fiscal, homologación y publicación siguen fuera de alcance/bloqueados.

## Master vigente y corte ODR — 2026-11-05

`master 822c431` integra PR #56 POSC-E. Las afirmaciones históricas posteriores que todavía describen POSC-B/T/U/E o PR #51 como pendientes no gobiernan el estado ejecutable actual. El siguiente corte activo es [rutas operativas de detalle](wip/20261105-blackstore-operational-detail-routes/meta.md), frontend-only y sin nuevas integraciones live.

## Candidato CLR-T09 local — 2026-11-05

Base `master c7ce4bd`, rama `codex/blackstore-clr-acceptance`: backend final
294/294 PASS y browser PostgreSQL 16/JAR/Angular 11/11 PASS en 5,6 min. Quedaron
cubiertos response-loss sin replay, cross-tab con mismo SID y RELEASE_PENDING
con reinicio/worker/cierre bloqueado y recuperación GET-only. La evidencia de
precio aceptada ahora atraviesa el reinicio del fixture sin fallback inventado.
Dos re-reviews Astra aprobaron `e3b342f` sin P0–P3. Falta comprobar el registro
documental final y cerrar CI del PR #51; homologación,
publicación y StoreCore live continúan bloqueados.

## Diseño POSC aprobado — 2026-10-20

[Carrito de mostrador y cobro explícito](wip/20261008-blackstore-pos-cart-explicit-payment/meta.md), origen PR #45 `79c612c78160135df0e9011d5bcd93533d14d4e8`: POSC-D aprobado por revisión coordinada técnica, seguridad y producto/UX, sin P0–P3 pendientes. Secuencia D/B/T/U/E: backend multiline versionado antes de tipos/journal y UX. Preserva fingerprints/journal v1; B/T/U/E, aceptación, CI y live permanecen pendientes en este head documental. Los estados históricos siguientes conservan sus fuentes y no sustituyen gates POSC.

### POSC-B local PASS, review pendiente — 2026-11-05

Sobre base `3a6a520555d499fceda835cf573f25921c922e5f`, el candidato POSC-B implementa reserva v3 multiline, AdmissionV2, metadata V13, lectura reconstruible y revalidación SID/terminal transaccional. Backend local: 311/311 PASS, cero omitidas; PG16 clean/upgrade incluido. Evidencia y límites en [POSC-B](wip/20261008-blackstore-pos-cart-explicit-payment/4-implementation/posc-b-evidence.md). No declara todavía review, CI, merge ni POSC-T/U/E.

**Validado:** 2026-10-07.
**Madurez:** core local fail-closed integrado; aceptación DCT aún parcial. Companion live y homologación pendientes.
**Git:** [BlackStore](https://github.com/AgustinFalcon/blackstore) privado. PR #26 MERGED, head `caab0a9`, merge master `a9887a3`. [CI PR 37634224683](https://github.com/AgustinFalcon/blackstore/actions/runs/37634224683) verde y [CI post-merge master 37634797108](https://github.com/AgustinFalcon/blackstore/actions/runs/37634797108) verde (frontend 34 s, backend 3 min 43 s). Sin tag ni publicación.

## Precedencia

1. Contrato HTTP canónico (StoreCore, no este repo):  
   `../StoreCore/sdd/wip/20260921-storecore-pos-integration-contract-v1/`  
   PIC-001..010 + L3 locales mergeados en StoreCore PR #19 (`18d18f7`). Módulo `DISABLED` fuera del test. Companion live NO-GO.
2. `sdd/wip/20260921-storecore-connector-adapter/` — ADP-001..010 + L3-001..003 locales en este `master` (fixture/localhost). PR #2 agrega el perfil opt-in `loopback` hacia `http://127.0.0.1:8080`. PR #5 ata el reserve a la variante y la versión de precio del catálogo vigente. `application.yml` sigue fixture y fail-closed. Live/canary/rollout bloqueados. No `/sdd.finish`.
3. `sdd/wip/20260923-blackstore-frontend-ux-system-v1/` — sistema visual POS (docs + Stitch). BSUX-ANG en las 5 rutas existentes. PR #3 muestra catálogo y caja locales. El browser no llama a StoreCore. Stitch `projects/17616515208002773612`.
4. `sdd/wip/20260921-blackstore-pilot/` — piloto companion (puertos/fixtures hasta GO).
5. `sdd/wip/20260921-blackstore-pos-core/` — **superseded** (`SUPERSEDED.md`). ISSUE/REVERSAL no ejecutable.
6. `sdd/PROJECT.md`, `sdd/PATTERNS.md`, `sdd/TRACEABILITY.md`, `sdd/RELEASE.md`

## Gate actual

PR #24 incorporó identidad staff fail-closed (`4055b28`): sesión opaca persistida, cookie/CSRF, RBAC/ownership y /sesion; elimina autoridad desde X-Actor-Id/X-Role. El corte runtime comercial durable (`e6a47a3`) incorporó PostgreSQL autoritativo, recovery y consulta de ventas tras reinicio. La auditoría anterior de memoria/identidad describe el estado previo a esos merges; no es el estado actual. Las evidencias browser/PostgreSQL de esos WIPs no sustituyen aceptación DCT.

[PR #26](https://github.com/AgustinFalcon/blackstore/pull/26) incorporó apertura/cierre/egresos de caja con transacción, auditoría y lock durable compartidos. Titular ACTIVE y exactamente CASHIER; autoridad de actor separada, denegaciones con auditoría independiente. Dos revisiones independientes GPT-6.1 Sol (bugs y seguridad/arquitectura) APPROVED sobre el head exacto `caab0a9`; ambos CI hospedados verdes.

## Corte DCT integrado — 2026-10-07

WIP [durable-cash-transaction-boundary](wip/20261006-durable-cash-transaction-boundary/meta.md), base `e6a47a32b5f21b9f020fc1f9f23a73a19e5ed4a7`, branch `fix/durable-cash-transaction-boundary`: `merged_partial_acceptance`. Regresión local final 153 tests / 39 suites / 0 failures/errors/skips; enfocada 22 PASS, PostgreSQL 18 local/crash/HTTP y teardown PASS, seis clases Docker-only excluidas. Las regresiones de 143/148/149/151 y revisiones pendientes son antecedentes conservados en el WIP, sustituidos por este resultado sobre el source final.

Implementation PASS para el corte mergeado; Review APPROVED exact-head; Integration PARTIAL. PostgreSQL 16 y browser real con reinicio DCT siguen pendientes: no se atribuye PASS por CI verde, MockMvc ni aceptación browser de otros cortes. Ver evidence/DCT-T05-postgres.md, DCT-T06-browser-restart.md, DCT-review-p2-resolution.md y DCT-authorization-denial-resolution.md del WIP; fallos y bloqueos históricos preservados.

Incremento de aceptación local 2026-10-07: harness Playwright/PG16/JAR y job separado dct-browser preparados; typechecks/discovery PASS, intento real BLOCKED antes de assertions por Docker pipe denegado. Review/CI sobre este nuevo source NOT_RUN. Ver evidence/DCT-browser-harness-20261007.md; no cambia el gate parcial ni hereda approvals del corte mergeado.

Libro de caja productivo, arqueo/diferencia, fórmulas y períodos SHIFT/DAY, E2E StoreCore+BlackStore con dos PostgreSQL, integración live, fiscal y MP-LIVE-05 permanecen pendientes. Homologation BLOCKED; Publication NOT_RUN. No /sdd.finish ni archivo del WIP.

## Estrategia de ramas para homologación

`master` recibe únicamente cortes core homologables y fail-closed, como tipos cerrados, UI local, documentación y CI. La integración operativa StoreCore↔BlackStore no entra en `master` durante esta homologación: se prepara en `release/1.0` sólo cuando facturación y Correo Argentino tengan su propia homologación completa. Hasta entonces, adapter live, credenciales, activación, canary y tráfico real permanecen fuera de alcance.
