# Estándar de evidencias

Cada evidencia debe identificar: **ID, fecha, VM, control, método, resultado esperado, resultado observado y conclusión**.

Ejemplo de ficha:

```markdown
### EVID-LAB003-001: Exposición SSH
- Fecha: [AAAA-MM-DD]
- Activo: LAB003-UBUNTU-01
- Prueba: revisión de sockets y escaneo desde VM auditora
- Esperado: solo puertos aprobados
- Observado: [resultado real]
- Evidencia: evidencias/EVID-LAB003-001.png
- Dictamen: [Pass/Fail/Not Tested]
```

## Seguridad de publicación

Anonimizar nombres internos, usuarios y correos; no exponer credenciales, tokens, claves, datos de producción ni topología corporativa. Evitar capturas que incluyan información personal. Mantener archivos originales en respaldo privado y publicar versiones sanitizadas. Nunca fabricar resultados ni usar una captura de instalación como prueba de eficacia de un control.
