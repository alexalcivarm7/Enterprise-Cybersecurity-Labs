# Metodología de implementación y validación

1. **Alcance:** objetivo, activos, límites, riesgo, controles CIS/NIST/ISO aplicables.
2. **Baseline:** versión, puertos, servicios, cuentas, configuración y estado funcional inicial.
3. **Implementación:** cambios controlados y reversibles.
4. **Pruebas:** positivas (servicio legítimo), negativas (acceso indebido), telemetría (logs/alertas).
5. **Comparación:** antes/después, hallazgos corregidos, falsos positivos, riesgos residuales.
6. **Entrega:** evidencias anonimizadas, dictamen, OVA probado si aplica, enlace al repositorio individual.

## Estados

`Planned` → `In Progress` → `Implemented` → `Validated` → `Published`.

**Implemented** = solución desplegada. **Validated** = pruebas reproducibles con resultados documentados. **Published** = repositorio público revisado para secretos y metadatos sensibles.

## Criterios de cierre

- [ ] Funcionalidad legítima comprobada.
- [ ] Controles evaluados con resultado real y fecha.
- [ ] Evidencias trazables y sanitizadas.
- [ ] Limitaciones y excepciones declaradas.
- [ ] Reversión o restauración comprobada cuando aplique.
- [ ] Red y dependencias documentadas.
- [ ] Importación OVA verificada si se distribuye.
