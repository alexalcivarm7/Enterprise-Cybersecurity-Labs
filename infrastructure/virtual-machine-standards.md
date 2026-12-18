# Estándar de máquinas virtuales

- Proyecto VMware: `LAB-###_NOMBRE_CORTO`.
- VM: `LAB###-ROL-NN` (ejemplo `LAB001-UBUNTU-01`).
- Plantillas limpias: `TPL-UBUNTU-SERVER`, `TPL-KALI`, `TPL-WIN11`, `TPL-WINSRV`.
- Clon **completo** para cada laboratorio exportable. Un clon vinculado depende de la plantilla original.
- Snapshots: `00_BASELINE`, `01_POST_CONFIG`, `02_VALIDATED`; registrar fecha, propósito y resultado.
- Snapshot no equivale a respaldo; realizar backup antes de cambios relevantes.
- Discos dinámicos según necesidad. Valores orientativos: Ubuntu Server 30 GB/2–4 GB RAM; Kali 40 GB/4 GB RAM; Windows 11 64 GB/8 GB RAM; Windows Server 60 GB/4–8 GB RAM.
- Exportar una OVA por VM; acompañar con `README-IMPORTACION.md`, `README-REDES.md` y SHA-256.
- Probar importación en entorno limpio. No publicar OVA con credenciales reales, secretos, tokens o información interna.
- Conservar VMs existentes sin alterarlas hasta tener respaldo y decisión explícita.
