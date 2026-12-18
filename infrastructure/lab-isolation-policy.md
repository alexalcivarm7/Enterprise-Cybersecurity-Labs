# Política de aislamiento

| Nivel | Tipo | Red recomendada | Restricción |
|---|---|---|---|
| A | Hardening benigno | NAT temporal para actualizaciones | No implica aislamiento de la LAN |
| B | Servicios y clientes de prueba | Segmento exclusivo host-only | Verificar acceso del host y rutas |
| C | Metasploitable y servicios vulnerables | Segmento exclusivo sin salida | Nunca Bridge ni redes de servicios propios |
| D | Análisis dinámico de malware | Entorno desechable especializado y contención adicional | No iniciar sin diseño y validación específicos |

No confiar solo en snapshots, NAT o etiquetas de red. Evitar carpetas compartidas, portapapeles bidireccional y arrastrar/soltar en entornos de alto riesgo. Validar ausencia de rutas no previstas y limitar conectividad. No usar credenciales ni datos corporativos reales. Las pruebas ofensivas solo sobre sistemas propios o autorizados.
