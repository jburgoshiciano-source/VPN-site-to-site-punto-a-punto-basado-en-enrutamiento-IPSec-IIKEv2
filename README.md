# VPN-site-to-site-punto-a-punto-basado-en-enrutamiento-IPSec-IIKEv2


## 📌 Información General

**Estudiante:** Juan Francisco Burgos Hiciano  

**Matrícula:** 2023-1981  

**Asignatura:** Seguridad en Redes

📹 Video demostración: https://youtu.be/DjeLUj_32Yw

| Campo | Detalle |
|---------|---------|
| Tipo de VPN | Site-to-Site Route-Based |
| Tecnología | Virtual Tunnel Interface (VTI) |
| Protocolo IKE | IKEv2 (RFC 7296) |
| Modo IPSec | Tunnel |
| Plataforma | Cisco IOS (GNS3 / IOU) |
| Método de autenticación | Pre-Shared Key (PSK) |

---

# 🎯 Objetivo

Implementar una VPN Site-to-Site basada en enrutamiento (Route-Based VPN) utilizando Virtual Tunnel Interfaces (VTI) protegidas mediante IPsec con IKEv2.

A diferencia de una VPN Policy-Based, donde el tráfico cifrado es definido mediante ACLs, en una VPN Route-Based el tráfico se cifra automáticamente cuando es enrutado a través de la interfaz Tunnel0.

Esta arquitectura permite:

- Mayor escalabilidad.
- Integración con protocolos de enrutamiento dinámico.
- Configuración más simple para múltiples redes.
- Mejor administración y monitoreo del túnel.

---

# 🌐 Topología de Red

### Dispositivos

- **IOU1:** ISP / Router de tránsito.
- **IOU2:** Peer VPN Site A.
- **IOU3:** Peer VPN Site B.
- **VPCS-1:** Host LAN-A.
- **VPCS-2:** Host LAN-B.

📌 El router ISP únicamente proporciona conectividad IP entre ambos peers y no participa en la negociación IPSec.

---

![Topología VPN](https://github.com/jburgoshiciano-source/VPN-site-to-site-punto-a-punto-basado-en-pol-ticas-IKEv1/blob/d23e0d65d52c49780f8bd311b8fe0ae018c5a713/vpn.png)

---

# 🗺️ Direccionamiento IP

| Dispositivo | Interfaz | Dirección IP | Función |
|------------|-----------|-------------|----------|
| IOU1 | e0/0 | 200.0.0.2/30 | WAN hacia Site A |
| IOU1 | e0/1 | 200.0.0.6/30 | WAN hacia Site B |
| IOU2 | e0/0 | 200.0.0.1/30 | WAN |
| IOU2 | e0/1 | 192.168.1.1/24 | LAN-A |
| IOU2 | Tunnel0 | 10.0.0.1/30 | VTI |
| IOU3 | e0/1 | 200.0.0.5/30 | WAN |
| IOU3 | e0/2 | 192.168.2.1/24 | LAN-B |
| IOU3 | Tunnel0 | 10.0.0.2/30 | VTI |
| VPCS-1 | eth0 | 192.168.1.10/24 | Host LAN-A |
| VPCS-2 | eth0 | 192.168.2.10/24 | Host LAN-B |

---

# 🔐 Parámetros de Seguridad

## IKEv2 (Fase 1)

| Parámetro | Valor |
|------------|---------|
| Cifrado | AES-CBC-256 |
| Integridad | SHA-256 |
| Grupo DH | 14 |
| Autenticación | Pre-Shared Key |
| PSK | VPN_S3CR3T |

---

## IPSec (Fase 2)

| Parámetro | Valor |
|------------|---------|
| Transform Set | ESP-AES-256 |
| Integridad | ESP-SHA256-HMAC |
| Modo | Tunnel |
| PFS | Grupo 14 |

---

# ⚙️ Configuración

## 🔹 IOU1 (ISP)

```bash
interface e0/0
 ip address 200.0.0.2 255.255.255.252
 no shutdown

interface e0/1
 ip address 200.0.0.6 255.255.255.252
 no shutdown
```

---

## 🔹 IOU2 (Site A)

### Interfaces

```bash
interface e0/0
 ip address 200.0.0.1 255.255.255.252
 no shutdown

interface e0/1
 ip address 192.168.1.1 255.255.255.0
 no shutdown

ip route 0.0.0.0 0.0.0.0 200.0.0.2
```

### IKEv2

```bash
crypto ikev2 proposal PROP_IKEv2
 encryption aes-cbc-256
 integrity sha256
 group 14

crypto ikev2 policy POL_IKEv2
 proposal PROP_IKEv2

crypto ikev2 keyring KR_IOU3
 peer PEER_IOU3
  address 200.0.0.5
  pre-shared-key local VPN_S3CR3T
  pre-shared-key remote VPN_S3CR3T

crypto ikev2 profile PROF_IKEv2
 match identity remote address 200.0.0.5 255.255.255.255
 authentication remote pre-share
 authentication local pre-share
 keyring local KR_IOU3
```

### IPSec

```bash
crypto ipsec transform-set TS_IKEv2 esp-aes 256 esp-sha256-hmac

crypto ipsec profile PROF_IPSEC_IKEv2
 set transform-set TS_IKEv2
 set ikev2-profile PROF_IKEv2
 set pfs group14
```

### Tunnel0 (VTI)

```bash
interface Tunnel0
 ip address 10.0.0.1 255.255.255.252
 tunnel source e0/0
 tunnel destination 200.0.0.5
 tunnel mode ipsec ipv4
 tunnel protection ipsec profile PROF_IPSEC_IKEv2
 no shutdown

ip route 192.168.2.0 255.255.255.0 10.0.0.2
```

---

## 🔹 IOU3 (Site B)

### Interfaces

```bash
interface e0/1
 ip address 200.0.0.5 255.255.255.252
 no shutdown

interface e0/2
 ip address 192.168.2.1 255.255.255.0
 no shutdown

ip route 0.0.0.0 0.0.0.0 200.0.0.6
```

### IKEv2

```bash
crypto ikev2 proposal PROP_IKEv2
 encryption aes-cbc-256
 integrity sha256
 group 14

crypto ikev2 policy POL_IKEv2
 proposal PROP_IKEv2

crypto ikev2 keyring KR_IOU2
 peer PEER_IOU2
  address 200.0.0.1
  pre-shared-key local VPN_S3CR3T
  pre-shared-key remote VPN_S3CR3T

crypto ikev2 profile PROF_IKEv2
 match identity remote address 200.0.0.1 255.255.255.255
 authentication remote pre-share
 authentication local pre-share
 keyring local KR_IOU2
```

### IPSec

```bash
crypto ipsec transform-set TS_IKEv2 esp-aes 256 esp-sha256-hmac

crypto ipsec profile PROF_IPSEC_IKEv2
 set transform-set TS_IKEv2
 set ikev2-profile PROF_IKEv2
 set pfs group14
```

### Tunnel0 (VTI)

```bash
interface Tunnel0
 ip address 10.0.0.2 255.255.255.252
 tunnel source e0/1
 tunnel destination 200.0.0.1
 tunnel mode ipsec ipv4
 tunnel protection ipsec profile PROF_IPSEC_IKEv2
 no shutdown

ip route 192.168.1.0 255.255.255.0 10.0.0.1
```

---

# 🖥️ Configuración de Hosts

### VPCS-1

```bash
ip 192.168.1.10 255.255.255.0 192.168.1.1
```

### VPCS-2

```bash
ip 192.168.2.10 255.255.255.0 192.168.2.1
```

---

# 🔍 Verificación

### Estado IKEv2

```bash
show crypto ikev2 sa
```

Resultado esperado:

```text
Status: READY
```

---

### Estado IPSec

```bash
show crypto ipsec sa
```

Verificar:

```text
pkts encaps > 0
pkts decaps > 0
```

---

### Estado del Túnel

```bash
show interface tunnel0
```

Resultado esperado:

```text
Tunnel0 is up
Line protocol is up
```

---

### Tabla de Rutas

```bash
show ip route
```

Debe aparecer:

```text
192.168.2.0/24 via 10.0.0.2
```

---

### Pruebas de Conectividad

```bash
ping 192.168.2.1 source 192.168.1.1
```

```bash
ping 192.168.1.1 source 192.168.2.1
```

```bash
VPCS-1> ping 192.168.2.10
```

---

# ✅ Indicadores de una VPN Route-Based

| Característica | Route-Based |
|---------------|-------------|
| Interfaz Tunnel0 | ✅ Sí |
| VTI | ✅ Sí |
| Crypto ACL | ❌ No |
| Crypto Map WAN | ❌ No |
| Enrutamiento mediante rutas | ✅ Sí |
| OSPF/EIGRP/BGP sobre túnel | ✅ Sí |

---

# 🧠 Conclusiones

- La VPN Route-Based con IKEv2 simplifica la administración del tráfico cifrado mediante interfaces VTI.
- El cifrado depende de la tabla de rutas y no de ACLs de tráfico interesante.
- IKEv2 proporciona una negociación más rápida y segura que IKEv1.
- La solución permite integrar protocolos de enrutamiento dinámico y escalar fácilmente a entornos empresariales.
- Las pruebas realizadas en GNS3 confirmaron conectividad cifrada exitosa entre las redes 192.168.1.0/24 y 192.168.2.0/24.
