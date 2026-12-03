# Laboratorio de redes desde cero · GNS3 y Cisco Packet Tracer

**Meta:** poder explicar por dónde viaja un paquete, configurar ese camino y demostrar con evidencia dónde se corta cuando algo falla. Podés hacer todo en tu notebook. Cada práctica empieza en un proyecto vacío salvo que elijas duplicar el proyecto indicado.

| Práctica | Dificultad | Pregunta que vas a responder |
|---|---|---|
| 01 · Primera LAN | Muy fácil | ¿Pueden comunicarse dos PCs sin router? |
| 02 · ARP y Ethernet | Muy fácil | ¿Cómo llega el primer ping si solo conozco una IP? |
| 03 · Máscara y subred | Fácil | ¿Por qué dos IP parecidas pueden pertenecer a redes distintas? |
| 04 · Puerta de enlace | Fácil | ¿Quién entrega el paquete en otra red? |
| 05 · DHCP | Fácil | ¿Cómo recibe una notebook su configuración automáticamente? |
| 06 · VLAN | Intermedia inicial | ¿Cómo separo equipos conectados al mismo switch? |
| 07 · Enlace troncal | Intermedia | ¿Cómo extiendo dos VLAN entre pisos con un cable? |
| 08 · Routing entre VLAN | Intermedia | ¿Cómo comunico dos áreas con un puerto de router? |
| 09 · Rutas estáticas | Intermedia | ¿Por qué hace falta una ruta de regreso? |
| 10 · OSPF y diagnóstico | Integradora | ¿Cómo aprenden dos sucursales las redes remotas? |

## Prepará tu mesa de trabajo

**Packet Tracer (PT).** Abrí un proyecto nuevo. Desde *End Devices* arrastrá PC-PT. Desde *Network Devices* elegí switches 2960 y routers 1941. En *Connections* usá el rayo de conexión automática o elegí los puertos de la tabla manualmente (cobre directo entre dispositivos distintos de tipo PC/switch o router/switch, cruzado entre switches o entre routers Ethernet). Si el rayo elige otro puerto, anotá cuál y ajustá el comando. Esperá que los enlaces queden verdes. Para guardar, usá *File → Save As* y asigná un nombre como `lab-01.pkt`.

**GNS3.** Creá un proyecto, arrastrá los nodos, conectalos con *Add a link* y arrancalos con el triángulo verde. Usá VPCS como terminal. Para las prácticas 01–03 alcanza el Ethernet switch integrado. En las demás podés usarlo siempre que el ejercicio no configure puertos de switch. Para las prácticas 06–08 usá IOSvL2 con consola Cisco y, para routing, IOSv con dos interfaces Ethernet. Estas appliances requieren una imagen compatible que tengas derecho a usar y, según la instalación, una GNS3 VM operativa. Importá la plantilla desde *File → Import appliance*, asociá la imagen solicitada y comprobá que el nodo arranque antes de cablear. [Primera topología en GNS3](https://docs.gns3.com/docs/getting-started/your-first-gns3-topology) · [Opciones de switching](https://docs.gns3.com/docs/using-gns3/beginners/switching-and-gns3)

### Cómo leer los planos y ejecutar los bloques

| Etiqueta del plano | Packet Tracer | GNS3 |
|---|---|---|
| PC · NIC | FastEthernet0 | Ethernet0 de VPCS |
| S · P1 / P2 / P3 / P4 | Fa0/1, Fa0/2, Fa0/3, Fa0/4 | Ethernet0–3 del switch integrado, o Gi0/0–Gi0/3 de IOSvL2 |
| R · G0/0 y G0/1 | GigabitEthernet0/0 y 0/1 del 1941 | Verificá los nombres reales en IOSv con `show ip interface brief` |

Los bloques IOS usan nombres de puertos de **Packet Tracer**. En IOSvL2 sustituí cada `fa0/1` por `gi0/0`, cada `fa0/2` por `gi0/1` y así sucesivamente, según tu cableado. Los switches de capa 2 de estas prácticas reenvían tramas sin una dirección IP de administración. En los planos, cada fila es un cable y cada par de extremos identifica exactamente dónde conectarlo.

- **PC en PT:** abrí *Desktop → IP Configuration → Static* y cargá IP, máscara decimal y gateway de su fila. Dejá vacío el gateway donde figure «—». Para probar, abrí *Desktop → Command Prompt*. Usá `ipconfig` para comprobar los valores.
- **VPCS:** clic derecho → *Console*. El bloque bajo cada tabla indica qué escribir en cada PC. Comprobá con `show ip` y guardá con `save` dentro de cada VPCS.
- **Cisco IOS:** abrí *CLI* en PT o *Console* en GNS3. Si aparece el asistente inicial, respondé `no` y pulsá Enter. `enable` abre el modo privilegiado (#), `configure terminal` permite hacer cambios y `end` vuelve a #. Ejecutá una línea por vez y revisá cualquier error antes de seguir. Desde #, guardá con `copy running-config startup-config` y aceptá el destino con Enter. Guardá también el proyecto.
- **Método:** armá el plano, leé la consigna y anotá tu predicción antes de abrir la resolución. Repetí un ping después de que los puertos estén activos, ya que el aprendizaje inicial de ARP puede demorar la primera respuesta.

## 01 · Primera LAN

**Desafío.** Conectá dos puestos de una oficina y verificá que se alcancen usando solo un switch.

**Concepto.** Una LAN reúne equipos en una red local. Una IP identifica una interfaz y la máscara indica qué parte de esa dirección identifica la red. En un /24, los primeros tres octetos identifican la red. Ambos puestos pertenecen a 192.168.1.0/24.

**Analogía y aplicación.** Como dos escritorios del mismo piso que intercambian un sobre por mensajería interna, los puestos se comunican dentro de la oficina.

### Topología y direccionamiento

| Extremo A | Extremo B |
| --- | --- |
| PC1 · NIC | S1 · P1 |
| PC2 · NIC | S1 · P2 |

**Redes del plano:** `192.168.1.0/24`.

| Equipo e interfaz | IPv4 | Máscara | Gateway |
| --- | --- | --- | --- |
| PC1 · NIC | 192.168.1.10 | 255.255.255.0 (/24) | — |
| PC2 · NIC | 192.168.1.20 | 255.255.255.0 (/24) | — |

<details>
<summary>Ver resolución, pruebas y diagnóstico</summary>

**Terminales.** En Packet Tracer cargá los valores de la tabla en IP Configuration. En GNS3 ejecutá en cada consola VPCS su comando correspondiente.

| Terminal | Comando VPCS |
| --- | --- |
| PC1 | `ip 192.168.1.10/24` |
| PC2 | `ip 192.168.1.20/24` |

**Prueba de aceptación.** Desde PC1 ejecutá `ping 192.168.1.20`. Desde PC2 ejecutá `ping 192.168.1.10`. Guardá una respuesta de cada extremo. El switch puede reenviar el tráfico aunque las PCs tengan el gateway vacío.

**Diagnóstico y evidencia.** Si falla, comprobá el enlace, la IP y la máscara de ambos extremos. Desconectá y reconectá el cable de PC2 para reconocer el síntoma de un enlace caído.

</details>

## 02 · ARP y Ethernet

**Desafío.** Averiguá qué dirección utiliza PC1 para entregar una trama a PC2. Trabajá en una copia del primer lab recién arrancada.

**Concepto.** Un ping usa ICMP sobre IP. En Ethernet, la trama también necesita una dirección MAC de destino. ARP pregunta en la LAN quién tiene determinada IPv4. El equipo dueño de la IP responde con su MAC. El switch aprende por qué puerto llegan las MAC de origen.

**Analogía y aplicación.** El recepcionista pregunta a toda la oficina quién ocupa un interno. Una vez que obtiene la respuesta, anota el escritorio y puede enviarle el siguiente sobre directamente.

### Topología y direccionamiento

| Extremo A | Extremo B |
| --- | --- |
| PC1 · NIC | S1 · P1 |
| PC2 · NIC | S1 · P2 |

**Redes del plano:** `192.168.1.0/24`.

| Equipo e interfaz | IPv4 | Máscara | Gateway |
| --- | --- | --- | --- |
| PC1 · NIC | 192.168.1.10 | 255.255.255.0 (/24) | — |
| PC2 · NIC | 192.168.1.20 | 255.255.255.0 (/24) | — |

<details>
<summary>Ver resolución, pruebas y diagnóstico</summary>

**Terminales.** En Packet Tracer cargá los valores de la tabla en IP Configuration. En GNS3 ejecutá en cada consola VPCS su comando correspondiente.

| Terminal | Comando VPCS |
| --- | --- |
| PC1 | `ip 192.168.1.10/24` |
| PC2 | `ip 192.168.1.20/24` |

**Prueba de aceptación.** Antes del ping ejecutá `arp -a` en PT o `show arp` en VPCS. Desde PC1 hacé `ping 192.168.1.20` y repetí la consulta ARP. Buscá 192.168.1.20 y anotá la MAC real que muestra tu práctica. En PT, usá Simulation con filtros ARP e ICMP y Capture/Forward. En GNS3, iniciá captura sobre el enlace de PC1 antes del primer ping si tenés Wireshark instalado.

**Diagnóstico y evidencia.** Una entrada ya aprendida puede evitar la consulta ARP. Para ver el intercambio desde cero, usá un proyecto nuevo. Compará la MAC de la entrada con la de PC2 (`ipconfig /all` en PT o `show ip` en VPCS).

</details>

## 03 · El límite de una subred

**Desafío.** Partí 192.168.3.0/24 en dos mitades y predecí qué pares pueden comunicarse sin router.

**Concepto.** /25 reserva 25 bits para red y deja 7 para hosts. Los bloques empiezan en .0 y .128. Sus direcciones de broadcast son .127 y .255. Los hosts utilizables van de .1 a .126 y de .129 a .254.

**Analogía y aplicación.** Dos departamentos pueden ocupar el mismo edificio y usar circuitos de correo diferentes. Compartir el switch físico tampoco garantiza que dos hosts se consideren vecinos IP.

### Topología y direccionamiento

| Extremo A | Extremo B |
| --- | --- |
| PC1 · NIC | S1 · P1 |
| PC2 · NIC | S1 · P2 |
| PC3 · NIC | S1 · P3 |

**Redes del plano:** `192.168.3.0/25`, `192.168.3.128/25`.

| Equipo e interfaz | IPv4 | Máscara | Gateway |
| --- | --- | --- | --- |
| PC1 · NIC | 192.168.3.10 | 255.255.255.128 (/25) | — |
| PC2 · NIC | 192.168.3.126 | 255.255.255.128 (/25) | — |
| PC3 · NIC | 192.168.3.130 | 255.255.255.128 (/25) | — |

<details>
<summary>Ver resolución, pruebas y diagnóstico</summary>

**Terminales.** En Packet Tracer cargá los valores de la tabla en IP Configuration. En GNS3 ejecutá en cada consola VPCS su comando correspondiente.

| Terminal | Comando VPCS |
| --- | --- |
| PC1 | `ip 192.168.3.10/25` |
| PC2 | `ip 192.168.3.126/25` |
| PC3 | `ip 192.168.3.130/25` |

**Prueba de aceptación.** En PC1 probá `ping 192.168.3.126` y `ping 192.168.3.130`. Esperá éxito en el primero y fallo en el segundo. Para trasladar PC3 a la primera subred, cambiale la IP a 192.168.3.125 con la misma máscara (VPCS: `ip 192.168.3.125/25`). Desde PC1 repetí `ping 192.168.3.125`.

**Diagnóstico y evidencia.** Explicá por qué .127 y .128 no son opciones para PC3 en estas dos /25. Guardá la prueba anterior y posterior al cambio.

</details>

## 04 · El router como puerta de enlace

**Desafío.** Comunicá una PC de administración con una PC que representa el puesto de monitoreo en otra red.

**Concepto.** El host aplica su máscara al destino. Para un destino remoto entrega la trama a la MAC del gateway y conserva la IP del destino final. El router consulta su tabla y reenvía por la interfaz correspondiente.

**Analogía y aplicación.** El gateway cumple el papel de la salida de un barrio. La etiqueta del paquete conserva la dirección del destinatario aunque el primer tramo termine en la oficina de reparto.

### Topología y direccionamiento

| Extremo A | Extremo B |
| --- | --- |
| PC1 · NIC | S1 · P1 |
| S1 · P2 | R1 · G0/0 |
| R1 · G0/1 | S2 · P2 |
| PC2 · NIC | S2 · P1 |

**Redes del plano:** `192.168.10.0/24`, `192.168.20.0/24`.

| Equipo e interfaz | IPv4 | Máscara | Gateway |
| --- | --- | --- | --- |
| PC1 · NIC | 192.168.10.10 | 255.255.255.0 (/24) | 192.168.10.1 |
| R1 · G0/0 | 192.168.10.1 | 255.255.255.0 (/24) | — |
| R1 · G0/1 | 192.168.20.1 | 255.255.255.0 (/24) | — |
| PC2 · NIC | 192.168.20.10 | 255.255.255.0 (/24) | 192.168.20.1 |

<details>
<summary>Ver resolución, pruebas y diagnóstico</summary>

**Terminales.** En Packet Tracer cargá los valores de la tabla en IP Configuration. En GNS3 ejecutá en cada consola VPCS su comando correspondiente.

| Terminal | Comando VPCS |
| --- | --- |
| PC1 | `ip 192.168.10.10/24 192.168.10.1` |
| PC2 | `ip 192.168.20.10/24 192.168.20.1` |

**R1**

```text
enable
configure terminal
interface g0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit
interface g0/1
 ip address 192.168.20.1 255.255.255.0
 no shutdown
 exit
end
```

**Prueba de aceptación.** Desde PC1 probá `ping 192.168.10.1` y luego `ping 192.168.20.10`. En R1 ejecutá `show ip interface brief` y `show ip route`. Ambas interfaces deben estar up/up y ambas redes deben aparecer como conectadas (C).

**Diagnóstico y evidencia.** Cambiá temporalmente el gateway de PC2 a 192.168.20.254. PC2 todavía alcanza su interfaz local del router, pero ya no puede devolver el ping a PC1. Restaurá .1 y verificá.

</details>

## 05 · DHCP para puestos de trabajo

**Desafío.** Hacé que dos PCs obtengan automáticamente IP, máscara y gateway del router.

**Concepto.** DHCP entrega una concesión por un tiempo. El cliente busca un servidor (Discover), recibe una oferta (Offer), solicita usarla (Request) y obtiene confirmación (ACK). Las exclusiones reservan direcciones para equipos configurados manualmente.

**Analogía y aplicación.** Como la recepción de un hotel, el servidor asigna un número disponible y registra a quién se lo prestó. En una oficina permite mover notebooks sin configurar cada una a mano.

### Topología y direccionamiento

| Extremo A | Extremo B |
| --- | --- |
| PC1 · NIC | S1 · P1 |
| PC2 · NIC | S1 · P2 |
| S1 · P3 | R1 · G0/0 |

**Redes del plano:** `192.168.50.0/24`.

| Equipo e interfaz | IPv4 | Máscara | Gateway |
| --- | --- | --- | --- |
| PC1 · NIC | DHCP | 255.255.255.0 (/24) | 192.168.50.1 |
| PC2 · NIC | DHCP | 255.255.255.0 (/24) | 192.168.50.1 |
| R1 · G0/0 | 192.168.50.1 | 255.255.255.0 (/24) | — |

<details>
<summary>Ver resolución, pruebas y diagnóstico</summary>

**Terminales.** Configurá primero el router que figura debajo. Luego seleccioná DHCP en ambas PCs de Packet Tracer. En GNS3 ejecutá en cada consola VPCS su comando correspondiente.

| Terminal | Comando VPCS |
| --- | --- |
| PC1 | `ip dhcp` |
| PC2 | `ip dhcp` |

**R1**

```text
enable
configure terminal
interface g0/0
 ip address 192.168.50.1 255.255.255.0
 no shutdown
 exit
ip dhcp excluded-address 192.168.50.1 192.168.50.99
ip dhcp excluded-address 192.168.50.111 192.168.50.254
ip dhcp pool PUESTOS
 network 192.168.50.0 255.255.255.0
 default-router 192.168.50.1
 exit
end
```

**Prueba de aceptación.** Configurá R1 primero. En cada PC de PT elegí DHCP en IP Configuration. En cada VPCS ejecutá `ip dhcp`. Verificá dos IP distintas entre .100 y .110, máscara /24 y gateway .1. En R1 ejecutá `show ip dhcp binding`. Desde cada PC hacé `ping 192.168.50.1`.

**Diagnóstico y evidencia.** Si no llega una concesión, verificá que G0/0 esté up/up y que cliente y servidor compartan la LAN. Registrá las IP reales asignadas. El orden puede cambiar.

</details>

## 06 · Separación por VLAN

**Desafío.** Separá una cámara de dos puestos de oficina conectados al mismo switch. PC3 representa la cámara.

**Concepto.** Una VLAN delimita un dominio de broadcast. Un puerto de acceso pertenece a una VLAN y recibe tramas normales del dispositivo final. En esta práctica usamos deliberadamente una misma subred IP en ambas VLAN para observar exclusivamente el aislamiento de capa 2.

**Analogía y aplicación.** Dos equipos pueden estar enchufados en el mismo armario de red y pertenecer a áreas separadas. El cableado físico por sí solo no te dice quién puede recibir la consulta ARP de un puesto.

### Topología y direccionamiento

| Extremo A | Extremo B |
| --- | --- |
| PC1 · NIC | S1 · P1 |
| PC2 · NIC | S1 · P2 |
| PC3 · NIC | S1 · P3 |

**Redes del plano:** `192.168.1.0/24`.

| Equipo e interfaz | IPv4 | Máscara | Gateway |
| --- | --- | --- | --- |
| PC1 · NIC | 192.168.1.10 | 255.255.255.0 (/24) | — |
| PC2 · NIC | 192.168.1.20 | 255.255.255.0 (/24) | — |
| PC3 · NIC | 192.168.1.30 | 255.255.255.0 (/24) | — |

<details>
<summary>Ver resolución, pruebas y diagnóstico</summary>

**Terminales.** En Packet Tracer cargá los valores de la tabla en IP Configuration. En GNS3 ejecutá en cada consola VPCS su comando correspondiente.

| Terminal | Comando VPCS |
| --- | --- |
| PC1 | `ip 192.168.1.10/24` |
| PC2 | `ip 192.168.1.20/24` |
| PC3 | `ip 192.168.1.30/24` |

**S1**

```text
enable
configure terminal
vlan 10
 name OFICINA
 exit
vlan 20
 name CAMARAS
 exit
interface fa0/1
 switchport mode access
 switchport access vlan 10
 exit
interface fa0/2
 switchport mode access
 switchport access vlan 10
 exit
interface fa0/3
 switchport mode access
 switchport access vlan 20
 exit
end
```

**Prueba de aceptación.** En S1 ejecutá `show vlan brief`. P1 y P2 deben figurar en VLAN 10 y P3 en VLAN 20. En PC1 ejecutá `ping 192.168.1.20` (responde) y `ping 192.168.1.30` (falla).

**Diagnóstico y evidencia.** Para confirmar la causa, mové P3 temporalmente a VLAN 10 con el mismo bloque de acceso y repetí el ping a .30. Volvé a dejar P3 en VLAN 20.

</details>

## 07 · Dos pisos y un troncal

**Desafío.** Extendé Oficina y Cámaras entre dos switches con un único enlace entre pisos.

**Concepto.** Un trunk 802.1Q transporta varias VLAN. Para las VLAN 10 y 20 de este ejercicio, el switch agrega una etiqueta al salir por el troncal y la retira al salir por un puerto de acceso. Ambos extremos del troncal deben transportar las VLAN previstas.

**Analogía y aplicación.** Un camión traslada cajas de dos departamentos. La etiqueta de cada caja permite que el personal del otro piso la entregue al departamento correcto.

### Topología y direccionamiento

| Extremo A | Extremo B |
| --- | --- |
| PC1 · NIC | S1 · P1 |
| PC2 · NIC | S1 · P2 |
| S1 · P3 | S2 · P3 |
| PC3 · NIC | S2 · P1 |
| PC4 · NIC | S2 · P2 |

**Redes del plano:** `192.168.10.0/24`, `192.168.20.0/24`.

| Equipo e interfaz | IPv4 | Máscara | Gateway |
| --- | --- | --- | --- |
| PC1 · NIC | 192.168.10.11 | 255.255.255.0 (/24) | — |
| PC2 · NIC | 192.168.20.12 | 255.255.255.0 (/24) | — |
| PC3 · NIC | 192.168.10.13 | 255.255.255.0 (/24) | — |
| PC4 · NIC | 192.168.20.14 | 255.255.255.0 (/24) | — |

<details>
<summary>Ver resolución, pruebas y diagnóstico</summary>

**Terminales.** En Packet Tracer cargá los valores de la tabla en IP Configuration. En GNS3 ejecutá en cada consola VPCS su comando correspondiente.

| Terminal | Comando VPCS |
| --- | --- |
| PC1 | `ip 192.168.10.11/24` |
| PC2 | `ip 192.168.20.12/24` |
| PC3 | `ip 192.168.10.13/24` |
| PC4 | `ip 192.168.20.14/24` |

**Troncal en IOSvL2.** Si la imagen rechaza `switchport mode trunk` por tener encapsulación automática, ejecutá primero `switchport trunk encapsulation dot1q` en esa interfaz y repetí `switchport mode trunk`. En el 2960 de PT alcanza con el bloque indicado.

**S1 y S2 · ejecutar completo en cada switch**

```text
enable
configure terminal
vlan 10
 name OFICINA
 exit
vlan 20
 name CAMARAS
 exit
interface fa0/1
 switchport mode access
 switchport access vlan 10
 exit
interface fa0/2
 switchport mode access
 switchport access vlan 20
 exit
interface fa0/3
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 exit
end
```

**Prueba de aceptación.** Ejecutá `show interfaces trunk` en ambos switches. P3 debe transportar 10 y 20. Desde PC1 hacé `ping 192.168.10.13` y desde PC2 `ping 192.168.20.14`. Ambos deben responder.

**Diagnóstico y evidencia.** En P3 de S1 dejá temporalmente `switchport trunk allowed vlan 10`. Repetí ambas pruebas. Solo debe fallar la de Cámaras. Restaurá `switchport trunk allowed vlan 10,20` y guardá evidencia de la recuperación.

</details>

## 08 · Routing entre VLAN

**Desafío.** Dale a cada VLAN su propia subred y comunicalas a través de un solo enlace físico hacia R1.

**Concepto.** Cada subinterfaz del router atiende una VLAN identificada por 802.1Q y ofrece un gateway distinto. Para llegar a otra VLAN, el paquete entra al router por una subinterfaz y sale por otra usando el mismo cable físico.

**Analogía y aplicación.** Es como un edificio con dos departamentos y una recepción compartida. Cada departamento tiene su propia ventanilla de salida y la recepción decide por cuál devolver el envío.

### Topología y direccionamiento

| Extremo A | Extremo B |
| --- | --- |
| PC1 · NIC | S1 · P1 |
| PC2 · NIC | S1 · P2 |
| S1 · P3 | R1 · G0/0 |

**Redes del plano:** `192.168.10.0/24`, `192.168.20.0/24`.

| Equipo e interfaz | IPv4 | Máscara | Gateway |
| --- | --- | --- | --- |
| PC1 · NIC | 192.168.10.10 | 255.255.255.0 (/24) | 192.168.10.1 |
| PC2 · NIC | 192.168.20.10 | 255.255.255.0 (/24) | 192.168.20.1 |
| R1 · G0/0.10 | 192.168.10.1 | 255.255.255.0 (/24) | — |
| R1 · G0/0.20 | 192.168.20.1 | 255.255.255.0 (/24) | — |

<details>
<summary>Ver resolución, pruebas y diagnóstico</summary>

**Terminales.** En Packet Tracer cargá los valores de la tabla en IP Configuration. En GNS3 ejecutá en cada consola VPCS su comando correspondiente.

| Terminal | Comando VPCS |
| --- | --- |
| PC1 | `ip 192.168.10.10/24 192.168.10.1` |
| PC2 | `ip 192.168.20.10/24 192.168.20.1` |

**Troncal en IOSvL2.** Si la imagen rechaza `switchport mode trunk` por tener encapsulación automática, ejecutá primero `switchport trunk encapsulation dot1q` en esa interfaz y repetí `switchport mode trunk`. En el 2960 de PT alcanza con el bloque indicado.

**S1**

```text
enable
configure terminal
vlan 10
 name OFICINA
 exit
vlan 20
 name CAMARAS
 exit
interface fa0/1
 switchport mode access
 switchport access vlan 10
 exit
interface fa0/2
 switchport mode access
 switchport access vlan 20
 exit
interface fa0/3
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 exit
end
```

**R1**

```text
enable
configure terminal
interface g0/0
 no ip address
 no shutdown
 exit
interface g0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
 exit
interface g0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 exit
end
```

**Prueba de aceptación.** En PC1 probá `ping 192.168.10.1`, en PC2 `ping 192.168.20.1` y finalmente en PC1 `ping 192.168.20.10`. En S1 revisá `show interfaces trunk`; en R1 `show ip route` debe mostrar ambas redes conectadas. G0/0 física queda sin IP.

**Diagnóstico y evidencia.** Si solo una VLAN alcanza su gateway, compará su ID en el puerto de acceso, la lista del troncal y la línea `encapsulation dot1Q` del router.

</details>

## 09 · Dos sedes con rutas estáticas

**Desafío.** Conectá dos LAN a través de un enlace /30. Hacé primero la prueba sin rutas y luego agregá un sentido por vez.

**Concepto.** Una ruta estática asocia un prefijo de destino con un siguiente salto alcanzable. En 10.0.0.0/30, .1 y .2 son hosts, .0 identifica la red y .3 es broadcast. Cada router conoce inicialmente sus dos redes conectadas.

**Analogía y aplicación.** Cada sucursal conoce el camino a su oficina y al transportista vecino. Las dos necesitan indicaciones sobre los envíos dirigidos a la sucursal opuesta, incluidos los de vuelta.

### Topología y direccionamiento

| Extremo A | Extremo B |
| --- | --- |
| PC1 · NIC | S1 · P1 |
| S1 · P2 | R1 · G0/0 |
| R1 · G0/1 | R2 · G0/1 |
| R2 · G0/0 | S2 · P2 |
| PC2 · NIC | S2 · P1 |

**Redes del plano:** `192.168.10.0/24`, `10.0.0.0/30`, `192.168.20.0/24`.

| Equipo e interfaz | IPv4 | Máscara | Gateway |
| --- | --- | --- | --- |
| PC1 · NIC | 192.168.10.10 | 255.255.255.0 (/24) | 192.168.10.1 |
| R1 · G0/0 | 192.168.10.1 | 255.255.255.0 (/24) | — |
| R1 · G0/1 | 10.0.0.1 | 255.255.255.252 (/30) | — |
| R2 · G0/1 | 10.0.0.2 | 255.255.255.252 (/30) | — |
| R2 · G0/0 | 192.168.20.1 | 255.255.255.0 (/24) | — |
| PC2 · NIC | 192.168.20.10 | 255.255.255.0 (/24) | 192.168.20.1 |

<details>
<summary>Ver resolución, pruebas y diagnóstico</summary>

**Terminales.** En Packet Tracer cargá los valores de la tabla en IP Configuration. En GNS3 ejecutá en cada consola VPCS su comando correspondiente.

| Terminal | Comando VPCS |
| --- | --- |
| PC1 | `ip 192.168.10.10/24 192.168.10.1` |
| PC2 | `ip 192.168.20.10/24 192.168.20.1` |

**R1 · interfaces**

```text
enable
configure terminal
interface g0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit
interface g0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
 exit
end
```

**R2 · interfaces**

```text
enable
configure terminal
interface g0/0
 ip address 192.168.20.1 255.255.255.0
 no shutdown
 exit
interface g0/1
 ip address 10.0.0.2 255.255.255.252
 no shutdown
 exit
end
```

**R1 · ruta de ida**

```text
enable
configure terminal
ip route 192.168.20.0 255.255.255.0 10.0.0.2
end
```

**R2 · ruta de retorno**

```text
enable
configure terminal
ip route 192.168.10.0 255.255.255.0 10.0.0.1
end
```

**Prueba de aceptación.** Tras configurar solo interfaces y PCs, en R1 `ping 10.0.0.2` debe responder. En PC1, `ping 192.168.20.10` debe fallar. Repetilo después de cada bloque de ruta: el ping extremo a extremo debe funcionar al completar el retorno. En cada router buscá la ruta S con `show ip route`.

**Diagnóstico y evidencia.** Si los routers se alcanzan pero las PCs no, comprobá sus gateways y las rutas a ambas LAN. En PC1 usá `tracert 192.168.20.10` en PT o `trace 192.168.20.10` en VPCS para observar los saltos.

</details>

## 10 · OSPF entre sucursales

**Desafío.** Reconstruí las dos sedes en un proyecto nuevo y lográ conectividad sin cargar rutas estáticas. Después diagnosticá una caída controlada.

**Concepto.** OSPF forma una vecindad entre routers, intercambia información de topología y calcula rutas. Ambos routers usan el área 0. La wildcard expresa qué bits pueden variar al seleccionar interfaces: 0.0.0.255 coincide con una /24 y 0.0.0.3 con una /30. Una interfaz pasiva permite anunciar la LAN sin buscar vecinos en ella.

**Analogía y aplicación.** Dos sucursales intercambian sus mapas de reparto. Si pierden la conexión, cada una deja de usar el camino aprendido de la otra. Esto ayuda a interpretar por qué un monitor puede perder una sede entera al mismo tiempo.

### Topología y direccionamiento

| Extremo A | Extremo B |
| --- | --- |
| PC1 · NIC | S1 · P1 |
| S1 · P2 | R1 · G0/0 |
| R1 · G0/1 | R2 · G0/1 |
| R2 · G0/0 | S2 · P2 |
| PC2 · NIC | S2 · P1 |

**Redes del plano:** `192.168.10.0/24`, `10.0.0.0/30`, `192.168.20.0/24`.

| Equipo e interfaz | IPv4 | Máscara | Gateway |
| --- | --- | --- | --- |
| PC1 · NIC | 192.168.10.10 | 255.255.255.0 (/24) | 192.168.10.1 |
| R1 · G0/0 | 192.168.10.1 | 255.255.255.0 (/24) | — |
| R1 · G0/1 | 10.0.0.1 | 255.255.255.252 (/30) | — |
| R2 · G0/1 | 10.0.0.2 | 255.255.255.252 (/30) | — |
| R2 · G0/0 | 192.168.20.1 | 255.255.255.0 (/24) | — |
| PC2 · NIC | 192.168.20.10 | 255.255.255.0 (/24) | 192.168.20.1 |

<details>
<summary>Ver resolución, pruebas y diagnóstico</summary>

**Terminales.** En Packet Tracer cargá los valores de la tabla en IP Configuration. En GNS3 ejecutá en cada consola VPCS su comando correspondiente.

| Terminal | Comando VPCS |
| --- | --- |
| PC1 | `ip 192.168.10.10/24 192.168.10.1` |
| PC2 | `ip 192.168.20.10/24 192.168.20.1` |

**R1**

```text
enable
configure terminal
interface g0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit
interface g0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
 exit
router ospf 1
 router-id 1.1.1.1
 passive-interface g0/0
 network 192.168.10.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
 exit
end
```

**R2**

```text
enable
configure terminal
interface g0/0
 ip address 192.168.20.1 255.255.255.0
 no shutdown
 exit
interface g0/1
 ip address 10.0.0.2 255.255.255.252
 no shutdown
 exit
router ospf 1
 router-id 2.2.2.2
 passive-interface g0/0
 network 192.168.20.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
 exit
end
```

**Prueba de aceptación.** Ejecutá `show ip ospf neighbor` en ambos routers y esperá el estado FULL (el sufijo puede variar). En `show ip route` buscá la LAN remota marcada O y el siguiente salto del tránsito. Desde PC1 hacé `ping 192.168.20.10`. Si duplicaste el lab 09, eliminá previamente en cada router su ruta estática con `no` seguido del comando `ip route` original, en configuración global.

**Diagnóstico y evidencia.** En R1 entrá a `configure terminal` → `interface g0/1` → `shutdown` → `end`. Observá el enlace, el vecino, la ruta remota y el ping. Restaurá con `no shutdown` en la misma interfaz, esperá FULL y repetí las cuatro comprobaciones. Registrá qué evidencia distingue un enlace caído de un gateway mal cargado en una PC.

</details>

## Cómo documentar tus prácticas en GitHub

Usá un directorio por laboratorio, por ejemplo `labs/01-primera-lan/`. Dentro guardá un `README.md`, una carpeta `evidencias/` con capturas o salidas de comandos y, cuando haya routers o switches configurados, `configs/` con un archivo de texto por equipo. En cada proyecto anotá el simulador, la versión, el modelo y los puertos realmente usados. Si lo repetís en ambas plataformas, etiquetá cada resultado con PT o GNS3.

1. **Antes de configurar**, dibujá o capturá la topología, transcribí los enlaces y el direccionamiento y escribí qué debería funcionar. Una predicción equivocada también sirve para aprender.
2. **Mientras configurás**, anotá los cambios por equipo. En IOS podés obtener la configuración final con `show running-config`. Guardá la sección relevante y los comandos de verificación por separado.
3. **Durante la prueba**, registrá origen, destino, comando exacto y resultado observado. Cuando provoques una falla, conservá la evidencia anterior, la de la falla y la posterior a la corrección.
4. **Al cerrar**, escribí cómo reproducir el lab desde cero y qué revisarías ante el mismo síntoma en una red real. En GNS3 podés documentar el modelo y la imagen requerida por nombre sin distribuir el archivo de imagen. Usá capturas y configuraciones del laboratorio.
5. **Para publicarlo desde el navegador**, abrí tu repositorio en GitHub. Con *Add file → Create new file* ingresá, por ejemplo, `labs/01-primera-lan/README.md`, pegá la plantilla completada y confirmá el commit. Dentro de esa carpeta usá *Add file → Upload files* para adjuntar evidencias. Usá rutas relativas en el README. Abrilo desde GitHub y verificá que la imagen y los enlaces se vean.

### Plantilla copiable para cada README.md

````markdown
# Lab NN · Título

## Objetivo y predicción
Quiero demostrar que […]. Antes de configurar, espero que […] porque […].

## Entorno
Fecha, simulador y versión, modelos de equipos e interfaces reales.

## Topología
![Topología con puertos](evidencias/topologia.png)

| Equipo y puerto | Conectado a | IPv4/prefijo | Gateway | VLAN o modo |
|---|---|---|---|---|
| […] | […] | […] | […] | […] |

## Procedimiento reproducible
1. Armé los enlaces […].
2. En el equipo […] apliqué […] para lograr […].
3. Guardé la configuración en [R1](configs/R1.txt).

## Pruebas
| Origen | Comando y destino | Esperado | Observado | Evidencia |
|---|---|---|---|---|
| […] | […] | […] | […] | [salida](evidencias/prueba.txt) |

## Incidente y recuperación
- Síntoma observado:
- Hipótesis:
- Comando que permitió comprobarla y dato que miré:
- Causa y corrección:
- Resultado al repetir la misma prueba:

## Qué aprendí
Explicación con mis palabras, analogía y un caso real donde lo usaría.
````

**Ejemplo de una entrada de diagnóstico (lab 07).** «PC2 alcanzaba a PC4 antes del cambio. Después, las cámaras dejaron de comunicarse entre pisos y las PCs de Oficina siguieron respondiendo. En S1, `show interfaces trunk` mostraba solo VLAN 10 en la lista permitida de P3. Volví a permitir 10 y 20. Repetí desde PC2 el ping a 192.168.20.14 y obtuve respuesta». Cuando hagas el laboratorio, reemplazá este ejemplo por tus observaciones y adjuntá ambas salidas.
