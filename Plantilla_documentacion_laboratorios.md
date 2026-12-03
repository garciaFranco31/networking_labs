# Cómo documentar tus laboratorios de redes

Usá un README por práctica, por ejemplo `labs/01-primera-lan/README.md`. Copiá el bloque de abajo, reemplazá los campos entre corchetes y elegí las preguntas de tu laboratorio en el banco del final. Antes de configurar, completá el objetivo, la predicción y la topología. Durante la práctica registrá los cambios. Al terminar, agregá tus resultados y explicá cualquier diferencia con tu predicción.

## Plantilla para copiar en el README

````markdown
# Lab [NN] · [Nombre de la práctica]

## 1. Objetivo y predicción

Quiero que [equipo de origen] pueda [acción] con [destino]. Voy a comprobarlo mediante [prueba concreta].
Antes de configurar, creo que [resultado] porque [concepto de redes que lo explica].

**Entorno:** [Packet Tracer o GNS3 y versión] · [modelos de equipos] · [proyecto vacío o copia de otro lab].

## 2. Topología y direccionamiento

[Pegá aquí el bloque Mermaid de esta práctica de la guía. Si preferís una captura del simulador, guardala como evidencias/topologia.png y usá la línea de imagen siguiente. Rotulá ambos extremos de cada enlace.]

![Topología con nombres de equipos y puertos](evidencias/topologia.png)

| Equipo y puerto local | Equipo y puerto remoto | Función del enlace / VLAN |
|---|---|---|
| [PC1 · interfaz] | [S1 · puerto real del simulador] | [Acceso a la LAN…] |

| Equipo e interfaz | IPv4/prefijo | Gateway | Método |
|---|---|---|---|
| [PC1 · interfaz] | [IP/prefijo observado] | [IP o no aplica] | [Manual o DHCP] |

[Una fila por cable en la primera tabla. En la segunda, una por interfaz con IP, incluidas las subinterfaces. Si usás DHCP, anotá la concesión real. Si el switch solo conmuta tramas, indicá «sin IP de administración».]

## 3. Configuración paso a paso

### Paso [N] · [Qué quiero conseguir]

**Equipo y punto de partida:** [Equipo, puerto y modo de consola o pantalla].
**Motivo:** [Qué necesita el tráfico para avanzar en este punto].

```text
[Pegá los comandos en orden, tal como los ejecutaste.]
```

| Comando o acción | ¿Por qué lo usé aquí? | ¿Qué cambió o qué información obtuve? |
|---|---|---|
| [Comando y parámetros] | [Qué resuelve y por qué elegí esos valores] | [Estado, salida o efecto esperado] |

**Comprobación del paso:** ejecuté [comando] en [equipo]. Observé [dato específico]. Esto indica que [interpretación].

[Repetí este bloque para cada paso. Si configuraste la IP desde la interfaz gráfica de Packet Tracer, escribí la ruta de menús, los campos y sus valores.]

## 4. Pruebas y evidencias

| Origen → destino | Prueba | Resultado esperado | Resultado observado | Evidencia |
|---|---|---|---|---|
| [PC1 → …] | [comando exacto] | [éxito o fallo y su motivo] | [salida real o pendiente] | [Ver salida](evidencias/prueba-01.txt) |

[En un lab de aislamiento, un ping que falla puede ser el resultado correcto. Agregá una prueba que deba responder para comprobar que el equipo tiene conectividad local.]

## 5. Diagnóstico y recuperación

- **Síntoma o falla que introduje:** [Qué dejó de funcionar y qué seguía funcionando].
- **Hipótesis:** [Qué causa explicaría ambos hechos].
- **Prueba decisiva:** [Equipo, comando y línea de salida que confirmó o descartó mi hipótesis].
- **Corrección:** [Qué cambié, en qué equipo y por qué].
- **Recuperación:** [Repetí la prueba original y registrá el resultado]. 

## 6. Preguntas y conclusión

1. [Copiá una pregunta del banco]. **Mi respuesta:** […]. **Mi evidencia:** […].
2. [Copiá otra pregunta]. **Mi respuesta:** […]. **Mi evidencia:** […].

**Aplicación real:** Si recibiera un ticket que dijera «[…]», empezaría por […] porque […].
**Aprendizaje:** Al principio esperaba […]. Después de observar […], ahora puedo explicar […].
````

## Un ejemplo de cómo explicar los comandos

**Lab 04 · Darle a PC1 una puerta de enlace.** PC1 está en `192.168.10.10/24`. Para enviar un paquete hacia la LAN `192.168.20.0/24`, necesita alcanzar un router de su propia red. En la consola de R1, partiendo del indicador `R1>`, el paso se documentaría así.

| Comando en orden | Por qué se usa en este paso |
|---|---|
| `enable` | Entro al modo privilegiado para poder iniciar la configuración. |
| `configure terminal` | Entro al modo de configuración global del router. |
| `interface g0/0` | Selecciono el puerto cableado al switch de PC1 según el plano. |
| `ip address 192.168.10.1 255.255.255.0` | Le doy a ese puerto una dirección de la misma /24 que PC1. Esa es la dirección que cargo como gateway en la PC. |
| `no shutdown` | Habilito administrativamente el puerto. También necesito que el cable y el otro extremo estén activos para que el enlace levante. |
| `end` | Vuelvo al modo privilegiado para verificar el resultado. |
| `show ip interface brief` | Busco la fila de G0/0. Espero ver la IP .1 y el estado up/up. |
  
**Cómo cerrar el paso.** Desde PC1 ejecutaría `ping 192.168.10.1` y guardaría la salida. Una respuesta demuestra que PC1 alcanza su gateway. Para demostrar comunicación entre LAN, configuraría también G0/1 y PC2 según la guía y probaría desde PC1 hacia `192.168.20.10`. En tu README anotá qué ocurrió en cada prueba.

## Preguntas guía para las diez prácticas

Para cada respuesta, citá al menos un dato que hayas observado en tu proyecto. Si tu resultado difiere del esperado, anotá qué hipótesis probarías a continuación.

| Lab | Antes de configurar | Después de probar | Evidencia que conviene guardar |
|---|---|---|---|
| 01 · Primera LAN | ¿Por qué PC1 puede llegar a PC2 con el gateway vacío? | Si desconectás PC2, ¿qué cambia en el enlace y en el ping? | IP y máscara de ambas PCs, ping de ida y vuelta. |
| 02 · ARP y Ethernet | ¿Cómo averigua PC1 la MAC de PC2 si solo conoce su IP? | ¿Qué entrada aparece en la tabla ARP y a qué interfaz corresponde? | Tabla ARP antes y después del primer ping. |
| 03 · Subredes | Con /25, ¿cuál es el último host utilizable de la subred que contiene 192.168.3.10? | ¿Por qué PC1 alcanza a PC3 al pasar de .130 a .125 sin mover el cable? | Cálculo de red y broadcast, y ambos pings. |
| 04 · Gateway | Para llegar a PC2 en otra red, ¿de quién necesita PC1 la MAC en el primer salto? | Con un gateway equivocado en PC2, ¿qué prueba local funciona y cuál falla? ¿Dónde se interrumpe el retorno? | IP de los gateways, rutas conectadas y pruebas desde las PCs. |
| 05 · DHCP | ¿Cuántas PCs pueden obtener una concesión simultánea si el rango va de .100 a .110? | ¿Cómo vinculás la IP que recibió cada PC con la concesión que muestra R1? | Configuración recibida y salida de `show ip dhcp binding`. |
| 06 · VLAN | Si las tres PCs comparten subred, ¿a cuáles debería llegar la consulta ARP de PC1? | ¿Qué explica que PC3 responda después de mover su puerto a VLAN 10? | `show vlan brief` y resultados antes y después del cambio. |
| 07 · Troncal | ¿Qué VLAN deben cruzar el enlace entre pisos? | Si solo quitás VLAN 20 del troncal, ¿por qué siguen comunicándose los puestos de Oficina? | Lista de VLAN permitidas y un ping de cada VLAN entre pisos. |
| 08 · Routing entre VLAN | ¿Qué subinterfaz debe recibir una trama que llega al router con etiqueta 20? | ¿Cómo demostrarías por separado que funciona cada gateway y que R1 enruta entre las VLAN? | Pings a ambos gateways, ping entre PCs y rutas conectadas. |
| 09 · Rutas estáticas | Si solo R1 conoce la LAN remota, ¿hasta dónde puede llegar la solicitud y qué pasa con la respuesta? | ¿Qué ruta de R2 permitió recuperar el ping de extremo a extremo? | Tabla de rutas de ambos routers y ping antes y después de agregar el retorno. |
| 10 · OSPF | ¿Sobre qué enlace deben formarse los vecinos y qué LAN esperás aprender en cada router? | Al bajar y restaurar G0/1, ¿qué observás en la interfaz, la vecindad, la ruta remota y el ping? | `show ip ospf neighbor`, `show ip route` y la misma prueba antes, durante y después. |

## Antes de publicar en GitHub

- [ ] Otra persona puede reconstruir el cableado y asignar las IP leyendo mi plano.
- [ ] Expliqué qué consigue cada paso y por qué elegí esos parámetros.
- [ ] Cada conclusión está respaldada por una salida o captura de mi simulador.
- [ ] Las rutas relativas del README abren las evidencias desde GitHub.
