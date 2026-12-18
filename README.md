# Enterprise Cybersecurity Labs

**Repositorio técnico maestro** para planificar y gobernar laboratorios independientes de infraestructura y ciberseguridad empresarial. No es una biografía, un manual de instalación universal ni un repositorio de discos virtuales.

## Alcance

- Catálogo progresivo de 60 escenarios, del hardening a Purple Team.
- Estándares de arquitectura VMware, aislamiento, evidencia y validación.
- Seguimiento del ciclo de vida y enlaces a repositorios individuales de implementaciones.
- **Cada laboratorio es autónomo**, se construye desde una plantilla limpia y puede distribuirse mediante OVA verificado.

## Navegación

| Ruta | Contenido |
|---|---|
| [Catálogo](catalog/README.md) | 60 ideas organizadas por especialidad; identificadores estables |
| [Redes VMware](infrastructure/vmware-network-design.md) | Inventario observado, riesgos y verificaciones pendientes |
| [Estándar de VMs](infrastructure/virtual-machine-standards.md) | Clones, snapshots, exportación y nomenclatura |
| [Política de aislamiento](infrastructure/lab-isolation-policy.md) | Niveles de confianza y restricciones |
| [Metodología](methodology/implementation-validation.md) | Criterios de evaluación y cierre |
| [Evidencias](methodology/evidence-standards.md) | Pruebas, metadatos y publicación segura |
| [Roadmap](roadmap/laboratory-roadmap.md) | Secuencia sugerida y estado real |
| [Implementaciones](implementations/README.md) | Enlaces a proyectos con repositorios propios |
| [Plantillas](templates/) | Fichas y reportes reutilizables |

## Estado del programa

**Diseño documental inicial.** No implica que los 60 laboratorios estén construidos o validados. Las pruebas de aislamiento efectivo de VMware siguen pendientes.

## Reglas

1. No declarar `Validated` sin evidencia de prueba funcional y de seguridad.
2. No publicar secretos, nombres internos, datos personales, direcciones públicas ni configuraciones sensibles.
3. No conectar VMs vulnerables o de análisis de malware a Bridge ni a redes con servidores propios.
4. No modificar VMs existentes para reutilizarlas sin respaldo y control de cambios.
5. Cada implementación relevante se publica en un repositorio separado; este repositorio conserva su ficha, estado y enlace.

## Próxima implementación propuesta

**LAB-003: Ubuntu Server Security Hardening**, pendiente de aprobación del diseño y creación. Se escogió como primera propuesta práctica por representar un servidor empresarial típico. La idea anterior de comenzar con Kali se conserva como **LAB-001**; ambos siguen planificados.
