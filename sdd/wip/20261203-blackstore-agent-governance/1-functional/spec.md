# Contrato funcional

1. Un agente que sólo lee AGENTS.md recibe las cuatro obligaciones y sus enlaces; las reglas del editor amplían ese resumen sin cambiar el alcance autorizado.
2. Las migraciones publicadas quedan protegidas por obligación forward e inmutabilidad; las versiones se coordinan en el SDD activo, sin reservar un número global ni modificar SQL en este corte.
3. Conjuntos finitos, Unknown, traducción única, etiquetas/reglas y pasos objeto siguen el diseño cerrado solicitado. Cambios de wire deben revisar todo el recorrido frontend/backend/DB.
4. Reviews y validaciones se atribuyen a head/base, repo, proveedor y ejecución concretos. Identidad solicitada no equivale a identidad runtime; fixture/local/CI/postmerge no se confunden.
5. Seguridad conserva autoridad staff y comercial, DB propia, privacidad, outbox durable y gates de integración. Una regla nueva no afirma que se corrigieron brechas históricas.
6. El resultado es revisable como diff documental; no añade automatización de CI ni prueba runtime por sí mismo. Commit local permitido; publicación y merge quedan fuera de esta autorización.
