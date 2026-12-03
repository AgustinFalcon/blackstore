# Diseño técnico

- AGENTS.md es la entrada portable. Cuatro archivos .cursor/rules/{migrations,closed-domain,pr-evidence,security}.mdc usan frontmatter description/alwaysApply true: son obligaciones transversales del repositorio, no globs de un framework.
- Cada archivo trata una preocupación y permanece por debajo de 50 líneas. El resumen portable retiene las obligaciones aunque un consumidor no cargue .mdc; enlaces relativos resuelven desde AGENTS.md.
- La allowlist deny-by-default de .gitignore admite sólo los directorios .cursor/rules y sus archivos .mdc para que las reglas se versionen sin force-add ni incluir configuración privada del editor.
- La regla de migraciones referencia la asignación del WIP aprobado; no cambia versiones existentes ni concede GO. Compara bytes contra un SHA publicado y pide PG16 limpio/upgrade/validate más permisos reales.
- Los tests existentes BlackStoreSchemaMigrationTest, StaffIdentityMigrationTest y CashAccountingMigrationPostgresTest son precedentes para instalación, rollback/retry y roles. No constituyen un gate general automático de inmutabilidad publicada; implementarlo requeriría otro corte.
- El gate PR exige metadata y reviews independientes exactas, separando identidad solicitada de verificable. Verificar jobs del workflow vigente; no fijar globalmente un censo histórico ni copiar el de StoreCore.
- Mantener la salvedad de PATTERNS sobre transiciones de reserva/pago. No reinterpretar estados históricos como completados ni cambiar el contrato del conector.
- Validación de este corte: frontmatter/nombres/enlaces, límite de líneas, alcance de archivos, ausencia de cambios runtime/SQL y git diff --check. No hace falta ejecutar backend/browser para un diff sólo documental; esa ausencia se registra.
