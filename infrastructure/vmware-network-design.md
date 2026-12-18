# Diseño de redes VMware Workstation

## Inventario reportado y verificado en PowerShell 5.1

| Red | VMware | Tipo | IP host | Subred | DHCP según captura | Uso |
|---|---|---|---|---|---|---|
| VMnet0 | VMnet0 | Bridge a Intel Wi-Fi 7 BE201 | Red doméstica | No determinada | N/D | Solo servidores propios confiables |
| Red_Servidores | VMnet2 | Host-only | 10.10.10.1 | 10.10.10.0/27 | Sí | Servidores de prueba |
| Red_Lan | VMnet3 | Host-only | 192.168.1.1 | 192.168.1.0/24 | Sí | Clientes |
| Red_Lan2 | VMnet4 | Host-only | 192.168.10.1 | 192.168.10.0/24 | Sí | Segunda LAN |
| Red_Wan | VMnet5 | Host-only | 192.168.50.1 | 192.168.50.0/24 | Sí | WAN simulada, no Internet |
| Red_Invitados | VMnet6 | Host-only | 192.168.30.1 | 192.168.30.0/24 | Sí | Invitados simulados |
| VMnet8 | VMnet8 | NAT | 192.168.228.1 | 192.168.228.0/24 | Sí | Descargas y actualizaciones |

VMnet1 y VMnet9 se vieron en selector, sin inventario confirmado. No asignar direcciones `.1` a routers virtuales en las redes existentes: ya están ocupadas por el host.

## Evidencia de auditoría de host

- `Get-NetIPInterface -AddressFamily IPv4`: **Forwarding Disabled** en todas las interfaces mostradas.
- `Get-Service SharedAccess`: **Stopped / Manual**.
- `Get-Service RemoteAccess`: **Stopped / Disabled**.
- Registro `HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters`, `IPEnableRouter`: **0**.

**Dictamen limitado:** enrutamiento IPv4 del host deshabilitado en las comprobaciones realizadas. **No se ha probado el aislamiento efectivo entre VMs, host y red doméstica.** NAT no constituye aislamiento de seguridad completo; host-only incluye conectividad del host si su adaptador está activo.

## Validaciones pendientes (solo lectura o pruebas controladas)

1. Inventario de rutas y gateways de cada VM.
2. Pruebas de conectividad entre redes con equipos de prueba, sin alterar servicios existentes.
3. Identificar VMs con más de una NIC y posibles funciones de router.
4. Verificar alcance de la red doméstica desde VMnet8.
5. Revisar firewall del host y configuraciones de ICS.
6. Definir segmento exclusivo por laboratorio vulnerable y documentar su importación OVA.

## Regla de diseño

No reutilizar redes que alojan servicios reales del propio laboratorio personal para sistemas intencionalmente vulnerables. Para cada proyecto exportable documentar red lógica, NIC, IP, máscara, gateway, DNS y equivalencias de VMnet en destino.
