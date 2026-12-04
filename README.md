Link del video: https://youtu.be/Zp-Uq1TS8MQ



# Práctica: Segmentación VLAN 50/60/99, Aislamiento de Invitados y Administración Restringida con FortiGate


El objetivo de este laboratorio es es segmentar la red en tres VLAN conectadas por trunk a un FortiGate. La VLAN de empleados tiene acceso normal, la de invitados queda aislada y limitada, y la administración solo se permite desde la VLAN 99.

---

## Topología

![Topologia](imagenes/Topologia.png)

### Herramientas y versiones

| Componente | Versión / Detalle |
|---|---|
| Plataforma | PNetLab |
| Firewall | FortiGate-VM64-KVM v7.0.9 |
| Switch | Cisco vIOS-L2 |
| PCs | Docker (Empleado, Invitado 1, Invitado 2, Admin) |
| Salida a Internet | Nodo Cloud NAT |

---

##  Direccionamiento (red base 14.10.0.0/16)

Matricula: 2025-1410

| VLAN | Rol | Red | Gateway (FortiGate) |
|---|---|---|---|
| 50 | Empleados | 14.10.50.0/24 | 14.10.50.1 |
| 60 | Invitados | 14.10.60.0/24 | 14.10.60.1 |
| 99 | Administración | 14.10.99.0/24 | 14.10.99.1 |

| Dispositivo | IP |
|---|---|
| Switch (administración) | 14.10.99.2 |
| PC Admin | DHCP |
| PC Empleado | DHCP |
| PC Invitado 1 | DHCP |
| PC Invitado 2 | DHCP |

### Hostname del FortiGate

![Hostname FTG](imagenes/Hostname_FTG.png)

### Interfaces

![Interfaces](imagenes/Interfaces_General.png)

---

## Configuración

###  Objetos de dirección

![Addresses](imagenes/Addresses.png)

###  Políticas de firewall

![Politicas](imagenes/Politicas%20firewall.png)


###  Límite de ancho de banda

- Traffic Shaper: `LIMITE_INVITADOS`, con Maximum Bandwidth de **200 kbps** (unos 16 KB/s).
- Traffic Shaping Policy: `SHAPE_INVITADOS`, con *Shared shaper* y *Reverse shaper* usando `LIMITE_INVITADOS`.

###  Horario de navegación

![Schedule](imagenes/Schedule_Horario.png)

###  Administración aislada

**FortiGate: trusted host**

![Trusted Hosts](imagenes/Trusted%20Divices.png)


---

##  Pruebas

###  Objetivo 2: VLANs, DHCP y NAT

| PC | Evidencia |
|---|---|
| Admin (VLAN 99) | ![DHCP Admin](imagenes/pruebas/DHCP_PC_Admin.png) |
| Empleado (VLAN 50) | ![DHCP Empleado](imagenes/pruebas/DHCP_PC_Empleado.png) |
| Invitado 1 (VLAN 60) | ![DHCP Invitado1](imagenes/pruebas/DHCP_PC_Invitado1.png) |
| Invitado 2 (VLAN 60) | ![DHCP Invitado2](imagenes/pruebas/DHCP_PC_Invitado2.png) |

**Salida a Internet por NAT**

![VLAN 50](imagenes/pruebas/vlan50_sale_internet.png)
![VLAN 99](imagenes/pruebas/Vlan99_sale_internet.png)
![Trafico de salida](imagenes/pruebas/salida_internet_Trafico.png)

### Objetivo 3: Aislamiento de invitados

**Solo salen por DNS, HTTP y HTTPS**

![Solo DNS HTTP HTTPS 1](imagenes/pruebas/Invitados_salen_solo_DNS%2CHTTPyHTTPS.png)
![Solo DNS HTTP HTTPS 2](imagenes/pruebas/Invitados_salen_solo_DNS%2CHTTPyHTTPS_2.png)

**Sin acceso a redes internas ni entre invitados**

![No internas 1](imagenes/pruebas/Invitados_NoSeComunican_interna.png)
![No internas 2](imagenes/pruebas/Invitados_NoSeComunican_interna_2.png)

### Objetivo 4: Límite de velocidad y horario

**Límite de velocidad** (prueba con `curl -o /dev/null -w "%{speed_download}"` sobre un archivo de 1 MB)

![Limite 1](imagenes/pruebas/Limite_velocidad.png)
![Limite 2](imagenes/pruebas/Limite_velocidad2.png)

Sin límite el enlace da unos 49-64 KB/s. Con la política activa, los invitados bajan a unos 16 KB/s.

**Horario**

| Dentro de rango (permitido) | Fuera de rango (bloqueado) |
|---|---|
| ![Dentro](imagenes/pruebas/Horario_dentro_de_rango.png) | ![Fuera](imagenes/pruebas/Horario_fuera_de_rango.png) |

###  Objetivo 5: Administración aislada

**SSH permitido desde la VLAN 99**

![SSH Admin](imagenes/pruebas/SSH_Administracion.png)

**Acceso denegado desde otras VLAN**

| Origen | Evidencia |
|---|---|
| Empleados | ![No Empleados](imagenes/pruebas/SSH_NoPuede_Empleados.png) |
| Invitados | ![No Invitados](imagenes/pruebas/SSH_NoPuede_Invitados.png) |
| Invitados (2) | ![No Invitados 2](imagenes/pruebas/SSH_NoPuede_Invitados2.png) |

**Logs de tráfico denegado en el FortiGate**

![Deny SSH](imagenes/pruebas/deny_ssh_trafico.png)
![Deny SSH red interna](imagenes/pruebas/deny_ssh_red_interna_trafico.png)
