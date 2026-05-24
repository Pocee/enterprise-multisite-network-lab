# Enterprise Multi-Site Network Lab

> Simulación de infraestructura corporativa en GNS3: dos sedes interconectadas con VLANs, Router-on-a-Stick, DHCP por subred, OSPF dinámico, NAT/PAT con salida real a Internet, Voice VLAN con DHCP Option 150, y autenticación MD5 en el plano de control. Construido y depurado desde cero.

![Cisco IOSv](https://img.shields.io/badge/Cisco-IOSv_15.9-1BA1E2?logo=cisco&logoColor=white)
![OSPF](https://img.shields.io/badge/Routing-OSPFv2-brightgreen)
![VLANs](https://img.shields.io/badge/Switching-802.1Q_Trunking-yellow)
![Services](https://img.shields.io/badge/Services-DHCP_%7C_NAT_%7C_VoIP-blue)
![Security](https://img.shields.io/badge/Hardening-OSPF_MD5-red)

---

### 🎥 Demo del laboratorio

[![Demo del Enterprise Multi-Site Network Lab](https://img.youtube.com/vi/ID9E6zSXLl8/hqdefault.jpg)](https://www.youtube.com/watch?v=ID9E6zSXLl8)

> [*Haz clic en la imagen para ver la demo en YouTube.*](https://www.youtube.com/watch?v=ID9E6zSXLl8)


## Contexto

Este laboratorio lo construí para consolidar conceptos de nivel CCNA en un entorno funcional, no guiado. El objetivo no era seguir un tutorial paso a paso, sino diseñar la red, tomar decisiones técnicas sobre el addressing y la segmentación, y resolver los errores que aparecen en IOS real, no en Packet Tracer.

Incluye una capa de pensamiento defensivo orientada a mi perfil Blue Team / SOC: cada decisión de configuración está justificada desde el punto de vista de la observabilidad y la segmentación.

---

## Topología

```
                        [ Internet ]
                             |
                         (nm-bridge)
                             |
                    G0/5 → 192.168.100.200
                ┌────────────┴────────────┐
                │         RT1 (HQ)        │
                │  Router-ID: 1.1.1.1     │
                │  G0/1 → 10.0.0.1/30     │──── OSPF Area 0 + MD5 ────┐
                │  G0/0 → trunk 802.1Q    │                           │
                └────────────┬────────────┘                 ┌─────────┴────────┐
                             │                              │   RT2 (Branch)   │
                            SW1                             │ Router-ID 2.2.2.2│
          ┌──────────────────┴──────────────────┐           │ G0/1 → 10.0.0.2  │
     VLAN 10 (DATA-HQ)                  VLAN 30 (VOICE-HQ)  │ G0/0 → trunk     │
     192.168.10.0/24                    192.168.30.0/24     └─────────┬────────┘
       PC1 · PC2                               PC3                    │ 
                                                                     SW2
                                                             ┌────────┴────────┐
                                                            VLAN 20 (DATA-BRANCH)
                                                               192.168.20.0/24
                                                                   PC5 · PC6
```

**Dispositivos GNS3:**
- `vios-adventerprisek9-m.SPA.159-3.M6` — Cisco vIOS Router (×2)
- `vios-switch-l2-20200929` — Cisco vIOS L2 Switch (×2)
- VPCS (×8) — endpoints para pruebas DHCP y conectividad

---

## Addressing Plan

| Dispositivo | Interfaz      | VLAN | Subred              | IP                  | Rol                    |
|-------------|---------------|------|---------------------|---------------------|------------------------|
| RT1         | `G0/0`        | —    | —                   | sin IP (trunk)      | Enlace físico 802.1Q   |
| RT1         | `G0/0.10`     | 10   | `192.168.10.0/24`   | `192.168.10.1`      | Gateway DATA-HQ        |
| RT1         | `G0/0.30`     | 30   | `192.168.30.0/24`   | `192.168.30.1`      | Gateway VOICE-HQ       |
| RT1         | `G0/1`        | —    | `10.0.0.0/30`       | `10.0.0.1`          | WAN Link               |
| RT1         | `G0/5`        | —    | `192.168.100.0/24`  | `192.168.100.200`   | NAT Outside / Internet |
| RT2         | `G0/0`        | —    | —                   | sin IP (trunk)      | Enlace físico 802.1Q   |
| RT2         | `G0/0.20`     | 20   | `192.168.20.0/24`   | `192.168.20.1`      | Gateway DATA-BRANCH    |
| RT2         | `G0/1`        | —    | `10.0.0.0/30`       | `10.0.0.2`          | WAN Link               |
| SW1         | `G0/0`        | —    | —                   | —                   | Trunk → RT1            |
| SW1         | `G0/1–G0/4`   | 10+30| —                   | —                   | Access+Voice PC1–PC4   |
| SW2         | `G0/0`        | —    | —                   | —                   | Trunk → RT2            |
| SW2         | `G0/1–G0/4`   | 20   | —                   | —                   | Access PC5–PC8         |

---

## Configuraciones por fase

### Fase 1:  Switches: VLANs, Access, Trunk y Voice

El switch IOSv L2 requiere especificar la encapsulación antes de activar el modo trunk. Si se intenta `switchport mode trunk` directamente, IOS lo rechaza: `Command rejected: An interface whose trunk encapsulation is "Auto" can not be configured to "trunk" mode.`

Los puertos de PCs usan `switchport voice vlan` para que el mismo puerto físico transporte tráfico de datos (sin tag, VLAN 10) y tráfico de voz (con tag 802.1Q VLAN 30) — el switch los separa automáticamente según el origen.

**SW1 (HQ):**
```cisco
enable
configure terminal
hostname SW1

vlan 10
 name DATA-HQ
vlan 30
 name VOICE-HQ
exit

! Puertos hacia PCs: modo access con Voice VLAN habilitada
interface range g0/1-4
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 30
exit

! Puerto hacia RT1: trunk obligatorio para transportar múltiples VLANs
! El orden importa: primero encapsulación, luego mode trunk
interface g0/0
 switchport trunk encapsulation dot1q
 switchport mode trunk
exit

end
write memory
```

**SW2 (Branch):**
```cisco
enable
configure terminal
hostname SW2

vlan 20
 name DATA-BRANCH
exit

interface range g0/1-4
 switchport mode access
 switchport access vlan 20
exit

interface g0/0
 switchport trunk encapsulation dot1q
 switchport mode trunk
exit

end
write memory
```

**Verificación:**
```cisco
show vlan brief
show interfaces trunk
show interfaces g0/1 switchport
```

En `show interfaces g0/1 switchport` debes ver:
```
Access Mode VLAN: 10 (DATA-HQ)
Voice VLAN: 30 (VOICE-HQ)
```

---

### Fase 2: Routers: interfaces y subinterfaces (Router-on-a-Stick)

La interfaz física `G0/0` no lleva IP, actúa solo como transporte 802.1Q. Las IPs de gateway viven en las subinterfaces, una por VLAN. Asignar IP en `G0/0` y en `G0/0.10` con la misma subred produce `% overlaps with GigabitEthernet0/0`.

**RT1 (HQ):**
```cisco
enable
configure terminal
hostname RT1

! Interfaz física: transporte trunk, sin IP
interface g0/0
 no ip address
 no shutdown
exit

! Subinterfaz para datos HQ (VLAN 10)
interface g0/0.10
 encapsulation dot1q 10
 ip address 192.168.10.1 255.255.255.0
exit

! Subinterfaz para voz HQ (VLAN 30)
interface g0/0.30
 encapsulation dot1q 30
 ip address 192.168.30.1 255.255.255.0
exit

! Enlace WAN punto a punto /30
interface g0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
exit

! Interfaz hacia Internet, puenteada al host vía nm-bridge
interface g0/5
 ip address 192.168.100.200 255.255.255.0
 no shutdown
exit

end
write memory
```

**RT2 (Branch):**
```cisco
enable
configure terminal
hostname RT2

interface g0/0
 no ip address
 no shutdown
exit

! Subinterfaz para datos Branch (VLAN 20)
interface g0/0.20
 encapsulation dot1q 20
 ip address 192.168.20.1 255.255.255.0
exit

interface g0/1
 ip address 10.0.0.2 255.255.255.252
 no shutdown
exit

end
write memory
```

**Verificación:**
```cisco
show ip interface brief
```

Resultado esperado RT1 — todas las subinterfaces en `up/up`:
```
GigabitEthernet0/0         unassigned      YES manual up    up
GigabitEthernet0/0.10      192.168.10.1    YES manual up    up
GigabitEthernet0/0.30      192.168.30.1    YES manual up    up
GigabitEthernet0/1         10.0.0.1        YES manual up    up
GigabitEthernet0/5         192.168.100.200 YES manual up    up
```

---

### Fase 3: DHCP: pools por subred + Option 150

Cada VLAN tiene su propio pool DHCP. Las exclusiones van antes de los pools para reservar IPs estáticas (gateways, servidores, impresoras). Si `show ip dhcp pool` muestra `Total addresses: 0`, falta el comando `network` dentro del pool.

`option 150` es específico de VoIP: indica al teléfono IP la dirección del servidor TFTP desde el que descargar su firmware y fichero de configuración. Sin este campo el teléfono arranca pero no puede registrarse contra un Call Manager.

**RT1:**
```cisco
configure terminal

ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.30.1 192.168.30.10

ip dhcp pool LAN_HQ
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
exit

ip dhcp pool VOICE_HQ
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
 dns-server 8.8.8.8
 option 150 ip 192.168.30.1
exit

end
write memory
```

**RT2:**
```cisco
configure terminal

ip dhcp excluded-address 192.168.20.1 192.168.20.10

ip dhcp pool LAN_BRANCH
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 8.8.8.8
exit

end
write memory
```

**Verificación:**
```cisco
show ip dhcp pool
show ip dhcp binding
show ip dhcp pool VOICE_HQ
```

`show ip dhcp pool VOICE_HQ` debe mostrar `Total addresses: 254` y `1 subnet is currently in the pool`.

---

### Fase 4: OSPF Área 0 + propagación de ruta por defecto

OSPF construye la adyacencia entre RT1 y RT2, intercambia LSAs y calcula las rutas óptimas. El `router-id` se asigna manualmente para que sea estable y predecible sin él, IOS elige automáticamente la IP más alta de una interfaz loopback o física, lo que puede cambiar al reiniciar.

`default-information originate` en RT1 es lo que permite que RT2 aprenda la ruta `0.0.0.0/0` vía OSPF. Sin este comando, los PCs de Branch tienen conectividad inter-sede pero no salen a Internet.

**RT1:**
```cisco
configure terminal

router ospf 1
 router-id 1.1.1.1
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.30.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
 default-information originate
exit

end
write memory
```

**RT2:**
```cisco
configure terminal

router ospf 1
 router-id 2.2.2.2
 network 192.168.20.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
exit

end
write memory
```

**Verificación:**
```cisco
show ip ospf neighbor
show ip route ospf
```

`show ip ospf neighbor` debe mostrar estado `FULL` en ambos routers.

`show ip route ospf` en RT2 debe incluir:
```
O     192.168.10.0/24 [110/2] via 10.0.0.1, GigabitEthernet0/1
O     192.168.30.0/24 [110/2] via 10.0.0.1, GigabitEthernet0/1
O*E2  0.0.0.0/0 [110/1] via 10.0.0.1, GigabitEthernet0/1
```

La entrada `O*E2` confirma que RT2 aprendió la ruta por defecto y puede reenviar tráfico a Internet a través de RT1.

---

### Fase 5: NAT/PAT + salida a Internet

NAT Overload (PAT) permite que todas las redes internas compartan la IP pública de `G0/5`. El router mantiene un registro de puertos para saber a qué host interno devolver cada respuesta.

La ruta estática por defecto se obtiene mirando la tabla de rutas del host Linux: `ip route | grep default`. En este lab el gateway del host es `192.168.100.1`.

**RT1 (único dispositivo con NAT):**
```cisco
configure terminal

! Ruta por defecto hacia el gateway del host (puenteado vía nm-bridge)
ip route 0.0.0.0 0.0.0.0 192.168.100.1

! Marcar interfaces internas como inside
interface g0/0
 ip nat inside
exit
interface g0/0.10
 ip nat inside
exit
interface g0/0.30
 ip nat inside
exit
interface g0/1
 ip nat inside
exit

! Marcar interfaz hacia Internet como outside
interface g0/5
 ip nat outside
exit

! ACL estándar: define qué subredes pueden ser traducidas
access-list 1 permit 192.168.10.0 0.0.0.255
access-list 1 permit 192.168.20.0 0.0.0.255
access-list 1 permit 192.168.30.0 0.0.0.255

! NAT Overload: traduce tráfico de ACL 1 usando la IP de G0/5
ip nat inside source list 1 interface g0/5 overload

end
write memory
```

**Verificación:**
```cisco
show ip nat statistics
show ip nat translations
show run | include nat
```

`show ip nat statistics` mostrará `Hits: 0` hasta que un PC genere tráfico. Una vez activo, `show ip nat translations` debe mostrar entradas del tipo:
```
Pro  Inside global           Inside local          Outside local    Outside global
icmp 192.168.100.200:1024    192.168.10.11:1024    8.8.8.8:1024     8.8.8.8:1024
```

---

### Fase 6: OSPF MD5: autenticación en el enlace WAN

Sin autenticación en el plano de control, un dispositivo con acceso físico al segmento WAN podría inyectar LSAs fraudulentos y redirigir tráfico entre sedes (route hijacking). MD5 exige que todos los mensajes OSPF lleven una firma criptográfica. Si la clave no coincide, el router descarta el paquete y la adyacencia no se establece.

Debe aplicarse con el mismo `key-id` y la misma contraseña en **ambos routers**. Un mismatch provoca caída de adyacencia (`%OSPF-5-ADJCHG: FULL to DOWN`).

**RT1 y RT2 (mismo bloque en los dos):**
```cisco
configure terminal

interface g0/1
 ip ospf authentication message-digest
 ip ospf message-digest-key 1 md5 TuClaveSegura123
exit

end
write memory
```

**Verificación:**
```cisco
show ip ospf neighbor
show ip ospf interface g0/1 | include Authentication
```

Resultado esperado:
```
Message digest authentication enabled
  Youngest key id is 1
```

---

## Verificación final completa

```cisco
! 1. Estado de todas las interfaces
show ip interface brief

! 2. Vecindad OSPF — debe mostrar FULL en ambos routers
show ip ospf neighbor

! 3. Tabla de rutas — deben aparecer rutas O y O*E2
show ip route ospf

! 4. Pools DHCP y leases activos
show ip dhcp pool
show ip dhcp binding

! 5. NAT: reglas y traducciones activas
show ip nat statistics
show ip nat translations

! 6. Autenticación MD5 en el enlace WAN
show ip ospf interface g0/1 | include Authentication

! 7. Trunking en switches
show interfaces trunk
show vlan brief

! 8. Desde VPCS — obtener IP y probar salida a Internet
ip dhcp
ping 8.8.8.8
```

### Resultados esperados por prueba

| Prueba | Comando | Resultado esperado |
|---|---|---|
| Adyacencia OSPF | `show ip ospf neighbor` | Estado `FULL` en ambos routers |
| Rutas inter-sede RT1 | `show ip route ospf` | `O 192.168.20.0/24 via 10.0.0.2` |
| Ruta por defecto RT2 | `show ip route ospf` | `O*E2 0.0.0.0/0 via 10.0.0.1` |
| Ruta estática RT1 | `show ip route` | `S* 0.0.0.0/0 [1/0] via 192.168.100.1` |
| Leases DHCP | `show ip dhcp binding` | IPs asignadas por pool |
| Pool Voice con Option 150 | `show ip dhcp pool VOICE_HQ` | `option 150 ip 192.168.30.1`, 254 direcciones |
| Trunk SW→RT activo | `show interfaces trunk` | `Gi0/0` en `trunking`, VLANs 10 y 30 |
| Voice VLAN en puerto | `show interfaces g0/1 switchport` | `Access VLAN: 10`, `Voice VLAN: 30` |
| NAT configurado | `show ip nat statistics` | Inside/outside correctas, regla ACL 1 |
| Traducciones NAT activas | `show ip nat translations` | Inside global = `192.168.100.200` |
| Auth MD5 en WAN | `show ip ospf interface g0/1` | `Message digest authentication enabled` |
| Ping RT1 → Internet | `ping 8.8.8.8` desde RT1 | `!!!!!` — 100% |
| Ping PC HQ → Internet | `ping 8.8.8.8` desde VPCS | Respuesta con TTL ~117 |
| Ping PC Branch → Internet | `ping 8.8.8.8` desde VPCS Branch | Requiere `default-information originate` activo |
| Conectividad inter-sede | `ping 192.168.20.x` desde PC HQ | Valida OSPF end-to-end |

---

## Perspectiva Blue Team

Cada decisión de configuración tiene una lectura defensiva:

**Segmentación VLAN**: limita el blast radius de un compromiso. Un host infectado en VLAN 10 no puede alcanzar VLAN 30 directamente tiene que pasar por el router, donde el tráfico es inspeccionable con ACLs y visible en logs.

**OSPF MD5**: la caída de adyacencia OSPF (`%OSPF-5-ADJCHG: FULL to DOWN`) es una alerta de alta prioridad en un SIEM, puede indicar un fallo de hardware, un cambio de configuración no planificado, o un intento de route hijacking. Con MD5, un dispositivo externo no puede inyectar rutas aunque tenga acceso físico al segmento WAN. Aun asi **MD5 es considerado hoy en dia inseguro y se recomienda SHA-256 aunque en la version utilizada de IOS no viene disponible. Con IOS 15.6+ / IOS-XE 16.6+ es posible configurarlo.**

**NAT Translations**: cada entrada en `show ip nat translations` correlaciona un host interno con su tráfico externo. En triaje de incidentes, si llega un IoC con una IP externa, la tabla NAT (o su equivalente en un firewall con logging habilitado) permite identificar qué host interno inició esa conexión.

**DHCP Logging**: `show ip dhcp binding` y `show ip dhcp conflict` son la primera línea para detectar rogue DHCP servers o intentos de DHCP starvation. Un pool que se vacía de golpe o un binding de una MAC desconocida son señales de anomalía.

**Voice VLAN aislada**: separar VoIP no es solo QoS. Permite ACLs específicas al tráfico SIP/RTP y facilita la detección de anomalías — tráfico web o SSH emergiendo de una VLAN que solo debería tener señalización es inmediatamente sospechoso.

---

## Cómo replicar el lab

**Requisitos:**
- GNS3 2.x con discos .qcow2 `vios-adventerprisek9-m.SPA.159-3.M6` y `vios-switch-l2-20200929`
- Interfaz de red del host puenteada para salida real a Internet

**Orden de configuración:**
1. VLANs + trunks en switches
2. Subinterfaces en routers
3. Pools DHCP
4. Ruta estática por defecto + OSPF
5. NAT/PAT
6. MD5 en enlace WAN

Los `running-config` completos (sanitizados) están en [`configs/`](./configs/).

---

## Estructura del repositorio

```
.
├── README.md
└── configs/
    ├── RT1_running-config.txt
    ├── RT2_running-config.txt
    ├── SW1_running-config.txt
    └── SW2_running-config.txt
```

---

## Autor

**Dani Poveda (Poce)** — Estudiante de ciberseguridad, enfoque Blue Team / SOC. BTL1 en preparación.

[dani.poveda.it@gmail.com](mailto:dani.poveda.it@gmail.com) · [github.com/Pocee](https://github.com/Pocee) · [HackTheBox](https://profile.hackthebox.com/profile/019cf63a-c8de-70d0-bfd1-04081bcbe94a)
