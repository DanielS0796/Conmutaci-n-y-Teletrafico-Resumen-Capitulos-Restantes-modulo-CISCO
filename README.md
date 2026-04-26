# Conceptos Basicos de Redes — Cisco Networking Academy

**Autor:** Daniel Felipe Guatibonza Suarez  
**Programa:** Ingenieria en Telecomunicaciones  
**Institucion:** Fundacion Universitaria Compensar  
**Asignatura:** Redes WAN  
**Curso:** Introduction to Networks (ITN) — Cisco NetAcad  
**Año:** 2026  

---

## Descripcion

Este repositorio contiene el resumen de los modulos del curso **Conceptos Basicos de Redes** de Cisco Networking Academy, correspondiente a los modulos 5 al 17. Cada modulo aborda un componente esencial de la comunicacion en redes, desde los principios basicos de transmision hasta los protocolos de la capa de aplicacion y las herramientas de diagnostico de red.

---

## Tabla de Contenidos

- [Modulo 5: Principios de Comunicacion](#modulo-5-principios-de-comunicacion)
- [Modulo 6: Medios de Red](#modulo-6-medios-de-red)
- [Modulo 7: La Capa de Acceso](#modulo-7-la-capa-de-acceso)
- [Modulo 8: El Protocolo de Internet](#modulo-8-el-protocolo-de-internet)
- [Modulo 9: IPv4 y Segmentacion de Redes](#modulo-9-ipv4-y-segmentacion-de-redes)
- [Modulo 10: Formatos y Reglas de Direccionamiento IPv6](#modulo-10-formatos-y-reglas-de-direccionamiento-ipv6)
- [Modulo 11: Direccionamiento Dinamico con DHCP](#modulo-11-direccionamiento-dinamico-con-dhcp)
- [Modulo 12: Puertas de Enlace a Otras Redes](#modulo-12-puertas-de-enlace-a-otras-redes)
- [Modulo 13: El Proceso ARP](#modulo-13-el-proceso-arp)
- [Modulo 14: Enrutamiento Entre Redes](#modulo-14-enrutamiento-entre-redes)
- [Modulo 15: TCP y UDP](#modulo-15-tcp-y-udp)
- [Modulo 16: Servicios de la Capa de Aplicacion](#modulo-16-servicios-de-la-capa-de-aplicacion)
- [Modulo 17: Utilidades de Prueba de Red](#modulo-17-utilidades-de-prueba-de-red)

---

## Modulo 5: Principios de Comunicacion

### Resumen

La comunicacion en redes se basa en el intercambio de mensajes entre dispositivos origen y destino a traves de un medio. Para que esta comunicacion sea posible, deben existir tres elementos fundamentales: la fuente del mensaje, el canal de transmision y el destino.

### Conceptos Clave

**Reglas de comunicacion (Protocolos)**  
Un protocolo es un conjunto de reglas acordadas que determinan como se transmite la informacion entre dispositivos. Los protocolos definen el formato, el tamano, la sincronizacion y la codificacion de los mensajes.

**Tipos de comunicacion segun destinatario**

| Tipo | Descripcion | Ejemplo |
|------|-------------|---------|
| Unicast | Un origen, un destino | HTTP, FTP |
| Multicast | Un origen, multiples destinos seleccionados | Video conferencia |
| Broadcast | Un origen, todos los destinos de la red | ARP request |

**Segmentacion y multiplexacion**  
Los datos se dividen en segmentos mas pequenos para ser transmitidos. Esto permite la multiplexacion, es decir, el uso del mismo canal por multiples conversaciones simultaneas. La segmentacion mejora la eficiencia y reduce el impacto de los errores, ya que solo es necesario retransmitir el segmento perdido, no el mensaje completo.

**Modelos de red**  
Existen dos modelos de referencia principales:

- **Modelo OSI (Open Systems Interconnection):** Modelo de 7 capas que describe las funciones de cada etapa de la comunicacion: Fisica, Enlace de datos, Red, Transporte, Sesion, Presentacion y Aplicacion.
- **Modelo TCP/IP:** Modelo de 4 capas utilizado en la internet actual: Acceso a la red, Internet, Transporte y Aplicacion.

**Encapsulamiento y desencapsulamiento**  
Cada capa agrega un encabezado (y en algunos casos un trailer) al dato recibido de la capa superior, formando una PDU (Protocol Data Unit). El proceso inverso en el destino se denomina desencapsulamiento.

| Capa OSI | PDU |
|----------|-----|
| Transporte | Segmento |
| Red | Paquete |
| Enlace de datos | Trama |
| Fisica | Bits |

---

## Modulo 6: Medios de Red

### Resumen

Los medios de red son los canales fisicos a traves de los cuales se transmiten los datos entre dispositivos. La seleccion del medio adecuado depende de factores como la distancia, el ancho de banda requerido, el costo y el entorno de instalacion.

### Conceptos Clave

**Tipos de medios de transmision**

| Medio | Tipo de senal | Distancia maxima aprox. | Uso tipico |
|-------|---------------|------------------------|------------|
| Cable de cobre (UTP) | Electrica | 100 m | LAN ethernet |
| Cable coaxial | Electrica | Varios km | TV por cable, ISP |
| Fibra optica | Luz | Decenas de km | WAN, backbone |
| Inalambrico (Wi-Fi) | Ondas de radio | 30–100 m interior | LAN inalambrica |

**Cableado de cobre**  
El cable UTP (Unshielded Twisted Pair) es el mas utilizado en redes LAN. Se clasifica por categorias (Cat5e, Cat6, Cat6a) que determinan el ancho de banda soportado. Sus principales vulnerabilidades son la interferencia electromagnetica (EMI) y la interferencia de radio frecuencia (RFI).

- **Cable directo (Straight-through):** Conecta dispositivos de diferente tipo (PC a switch, switch a router).
- **Cable cruzado (Crossover):** Conecta dispositivos del mismo tipo (PC a PC, switch a switch). En equipos modernos con Auto-MDIX esto se gestiona automaticamente.

**Fibra optica**  
Transmite datos mediante pulsos de luz a traves de un nucleo de vidrio o plastico. Es inmune a la EMI y permite largas distancias sin degradacion de la senal. Existen dos tipos:

- **Monomodo (SMF):** Nucleo muy pequeno, larga distancia, usa laser.
- **Multimodo (MMF):** Nucleo mas grande, distancias cortas, usa LED.

**Medios inalambricos**  
Utilizan el espectro electromagnetico para transmitir datos. Los estandares mas comunes son:

| Estandar | Banda | Velocidad maxima |
|----------|-------|-----------------|
| 802.11b | 2.4 GHz | 11 Mbps |
| 802.11g | 2.4 GHz | 54 Mbps |
| 802.11n | 2.4 / 5 GHz | 600 Mbps |
| 802.11ac | 5 GHz | 1.3 Gbps+ |

---

## Modulo 7: La Capa de Acceso

### Resumen

La capa de acceso corresponde a las capas 1 y 2 del modelo OSI (Fisica y Enlace de datos). Es responsable de la transmision de tramas entre dispositivos dentro de la misma red local y del control de acceso al medio compartido.

### Conceptos Clave

**Subcapas del enlace de datos**  
La capa de enlace de datos se divide en dos subcapas:

- **LLC (Logical Link Control):** Se comunica con las capas superiores e identifica el protocolo de capa de red utilizado.
- **MAC (Media Access Control):** Controla el acceso al medio fisico y proporciona el direccionamiento de hardware.

**Direcciones MAC**  
La direccion MAC es un identificador unico de 48 bits (6 bytes) asignado a cada interfaz de red. Se expresa en hexadecimal (ej. `00:1A:2B:3C:4D:5E`). Los primeros 24 bits identifican al fabricante (OUI) y los ultimos 24 bits son asignados por el fabricante.

**Funcionamiento del switch**  
El switch opera en la capa 2 y toma decisiones de reenvio basadas en la tabla de direcciones MAC (tabla CAM). Su proceso de aprendizaje es el siguiente:

1. El switch recibe una trama y registra la direccion MAC origen en su tabla.
2. Consulta la direccion MAC destino en la tabla.
3. Si la encuentra, reenvía la trama solo por el puerto correspondiente (unicast).
4. Si no la encuentra, reenvía la trama por todos los puertos excepto el de origen (flooding).

**Metodos de reenvio del switch**

| Metodo | Descripcion | Latencia |
|--------|-------------|----------|
| Store-and-forward | Recibe la trama completa antes de reenviar | Mayor |
| Cut-through | Reenvía al leer solo la MAC destino | Menor |

**Control de acceso al medio (CSMA/CD y CSMA/CA)**

- **CSMA/CD:** Usado en ethernet con cable. Detecta colisiones y retransmite.
- **CSMA/CA:** Usado en redes inalambricas. Evita colisiones esperando antes de transmitir.

---

## Modulo 8: El Protocolo de Internet

### Resumen

El Protocolo de Internet (IP) opera en la capa de red (capa 3 del modelo OSI) y es responsable del direccionamiento logico y el enrutamiento de paquetes entre redes. IP es un protocolo sin conexion y de mejor esfuerzo, lo que significa que no garantiza la entrega ni el orden de los paquetes.

### Conceptos Clave

**Caracteristicas de IP**

- **Sin conexion:** No establece un circuito dedicado antes de enviar datos.
- **Mejor esfuerzo:** No garantiza la entrega; la confiabilidad es responsabilidad de capas superiores (TCP).
- **Independiente del medio:** Puede operar sobre cualquier tecnologia de capa 2.

**Estructura del paquete IPv4**

| Campo | Descripcion |
|-------|-------------|
| Version | Indica IPv4 (valor 4) |
| TTL | Tiempo de vida; se decrementa en cada salto para evitar bucles |
| Protocolo | Indica el protocolo de capa superior (TCP=6, UDP=17, ICMP=1) |
| IP origen | Direccion del dispositivo emisor |
| IP destino | Direccion del dispositivo receptor |

**Limitaciones de IPv4**  
IPv4 utiliza direcciones de 32 bits, lo que permite aproximadamente 4.300 millones de direcciones unicas. El agotamiento de este espacio impulso el desarrollo de IPv6 y el uso de tecnicas como NAT (Network Address Translation).

**Coexistencia de IPv4 e IPv6**  
Durante la transicion, los dispositivos pueden operar en modo de doble pila (dual stack), ejecutando simultaneamente IPv4 e IPv6. Tambien se utilizan tecnicas como tunneling (encapsular paquetes IPv6 dentro de IPv4) y traduccion de direcciones (NAT64).

---

## Modulo 9: IPv4 y Segmentacion de Redes

### Resumen

Una direccion IPv4 consta de 32 bits divididos en cuatro octetos. La mascara de subred determina que parte de la direccion identifica la red y que parte identifica el host. La segmentacion de redes (subnetting) permite dividir un espacio de direcciones en subredes mas pequenas y manejables.

### Conceptos Clave

**Estructura de una direccion IPv4**

```
Direccion:  192.168.1.10
Mascara:    255.255.255.0  (/24)
Red:        192.168.1.0
Broadcast:  192.168.1.255
Rango hosts: 192.168.1.1 — 192.168.1.254
```

**Clases de direcciones IPv4 (classfull)**

| Clase | Rango primer octeto | Uso |
|-------|--------------------|----|
| A | 1 – 126 | Redes muy grandes |
| B | 128 – 191 | Redes medianas |
| C | 192 – 223 | Redes pequenas |
| D | 224 – 239 | Multicast |
| E | 240 – 255 | Experimental |

**Direcciones privadas (RFC 1918)**

| Rango | Clase |
|-------|-------|
| 10.0.0.0 – 10.255.255.255 | A |
| 172.16.0.0 – 172.31.255.255 | B |
| 192.168.0.0 – 192.168.255.255 | C |

**Subnetting**  
El subnetting permite dividir una red en subredes mas pequenas tomando bits prestados del campo de host para el campo de red. La formula clave es:

```
Numero de subredes = 2^n        (n = bits prestados)
Hosts por subred   = 2^h - 2    (h = bits de host restantes)
```

**Ejemplo de subnetting /26**

```
Red base:         192.168.1.0/24
Mascara /26:      255.255.255.192
Subredes:         4  (2^2)
Hosts por subred: 62 (2^6 - 2)

Subred 1: 192.168.1.0   — 192.168.1.63
Subred 2: 192.168.1.64  — 192.168.1.127
Subred 3: 192.168.1.128 — 192.168.1.191
Subred 4: 192.168.1.192 — 192.168.1.255
```

**VLSM (Variable Length Subnet Masking)**  
Permite usar mascaras de diferente longitud dentro de la misma red, optimizando el uso del espacio de direcciones al asignar solo los hosts necesarios a cada subred.

---

## Modulo 10: Formatos y Reglas de Direccionamiento IPv6

### Resumen

IPv6 utiliza direcciones de 128 bits, lo que proporciona un espacio de aproximadamente 340 undecillones de direcciones. Fue disenado para resolver el agotamiento de IPv4 y ofrece mejoras en enrutamiento, seguridad y configuracion automatica.

### Conceptos Clave

**Formato de una direccion IPv6**  
Se representa en ocho grupos de cuatro digitos hexadecimales separados por dos puntos:

```
2001:0DB8:0000:0000:0000:FF00:0042:8329
```

**Reglas de abreviacion**

1. Omitir los ceros a la izquierda dentro de cada grupo:
```
2001:DB8:0:0:0:FF00:42:8329
```

2. Reemplazar uno o mas grupos consecutivos de solo ceros con `::` (solo una vez por direccion):
```
2001:DB8::FF00:42:8329
```

**Tipos de direcciones IPv6**

| Tipo | Prefijo | Descripcion |
|------|---------|-------------|
| Global Unicast | 2000::/3 | Equivalente a IP publica |
| Link-local | FE80::/10 | Solo valida en el enlace local |
| Loopback | ::1/128 | Equivalente a 127.0.0.1 |
| Multicast | FF00::/8 | Reemplaza al broadcast |
| Unique Local | FC00::/7 | Equivalente a IP privada |

**Configuracion de direcciones IPv6**  
Existen tres metodos para asignar una direccion IPv6 a un host:

- **Estatica:** Configuracion manual por el administrador.
- **SLAAC (Stateless Address Autoconfiguration):** El host genera su propia direccion combinando el prefijo anunciado por el router y su EUI-64 (derivado de la MAC).
- **DHCPv6:** Servidor DHCP asigna la direccion (con estado o sin estado).

---

## Modulo 11: Direccionamiento Dinamico con DHCP

### Resumen

El protocolo DHCP (Dynamic Host Configuration Protocol) permite la asignacion automatica de parametros de red a los dispositivos, eliminando la necesidad de configuracion manual en cada host. Opera en la capa de aplicacion y utiliza el puerto UDP 67 (servidor) y 68 (cliente).

### Conceptos Clave

**Proceso DORA**  
El proceso de asignacion de una direccion IP mediante DHCP se realiza en cuatro pasos:

| Paso | Mensaje | Descripcion |
|------|---------|-------------|
| 1 | DHCP Discover | El cliente envia un broadcast buscando servidores DHCP |
| 2 | DHCP Offer | El servidor ofrece una direccion IP disponible |
| 3 | DHCP Request | El cliente solicita formalmente la direccion ofrecida |
| 4 | DHCP Acknowledge | El servidor confirma la asignacion |

**Parametros asignados por DHCP**
- Direccion IP
- Mascara de subred
- Gateway predeterminado
- Servidor DNS

**Tiempo de concesion (Lease Time)**  
Cada direccion asignada tiene un tiempo de concesion. Antes de que expire, el cliente intenta renovar la asignacion enviando un DHCP Request directamente al servidor.

**DHCP Relay Agent**  
Cuando el servidor DHCP se encuentra en una red diferente a la del cliente, se configura un agente de retransmision (relay agent) en el router. Este reenvía los mensajes broadcast del cliente como unicast hacia el servidor DHCP.

**DHCPv6**  
Para IPv6 existen dos variantes:
- **DHCPv6 sin estado:** Proporciona parametros adicionales (DNS) pero no la direccion (usada junto con SLAAC).
- **DHCPv6 con estado:** Asigna la direccion completa y todos los parametros, similar a DHCPv4.

---

## Modulo 12: Puertas de Enlace a Otras Redes

### Resumen

El gateway predeterminado (puerta de enlace) es el dispositivo de capa 3 —generalmente un router— al que un host envia los paquetes destinados a redes externas. Sin un gateway configurado, el host no puede comunicarse fuera de su propia subred.

### Conceptos Clave

**Funcionamiento del gateway**  
Cuando un host desea enviar un paquete:

1. Compara la IP destino con su propia red (usando la mascara de subred).
2. Si el destino esta en la misma red, envia directamente al host usando ARP.
3. Si el destino esta en otra red, envia el paquete al gateway predeterminado.

**El router como gateway**  
El router tiene al menos dos interfaces: una conectada a la red local (LAN) y otra conectada a la red externa (WAN o Internet). Cuando recibe un paquete, consulta su tabla de enrutamiento para determinar por cual interfaz reenviarlo.

**Tabla de enrutamiento**  
La tabla de enrutamiento contiene rutas que indican como llegar a cada red destino. Los tipos de rutas son:

| Tipo | Descripcion |
|------|-------------|
| Directamente conectada | Red conectada fisicamente a una interfaz del router |
| Estatica | Configurada manualmente por el administrador |
| Dinamica | Aprendida mediante protocolos de enrutamiento (RIP, OSPF, EIGRP) |
| Ruta por defecto | Usada cuando no existe una ruta especifica (0.0.0.0/0) |

**NAT (Network Address Translation)**  
NAT permite que multiples dispositivos con IP privada compartan una o pocas IPs publicas para acceder a Internet. El router traduce las direcciones privadas a la IP publica y mantiene una tabla de traducciones.

---

## Modulo 13: El Proceso ARP

### Resumen

ARP (Address Resolution Protocol) es el protocolo de la capa 2/3 encargado de resolver direcciones IP en direcciones MAC. Cuando un dispositivo conoce la IP destino pero no su MAC, utiliza ARP para obtenerla antes de enviar la trama Ethernet.

### Conceptos Clave

**Proceso ARP paso a paso**

1. El host origen verifica si la MAC destino esta en su tabla ARP (cache).
2. Si no esta, envia un **ARP Request** en broadcast a toda la red local.
3. El host con la IP solicitada responde con un **ARP Reply** en unicast, indicando su MAC.
4. El host origen almacena la respuesta en su cache ARP para futuras comunicaciones.

**Tabla ARP**  
La tabla ARP almacena las correspondencias IP-MAC de forma temporal. Las entradas tienen un tiempo de vida (TTL) y se eliminan si no se usan.

```
Comando para ver la tabla ARP en Windows/Linux:
arp -a
```

**ARP en accion — ejemplo**

```
Host A quiere enviar a 192.168.1.20
Host A no tiene la MAC en su cache

ARP Request (broadcast):
  "¿Quien tiene 192.168.1.20? Digame 192.168.1.10"

ARP Reply (unicast desde 192.168.1.20):
  "192.168.1.20 esta en AA:BB:CC:DD:EE:FF"

Host A actualiza su tabla ARP y envia la trama.
```

**ARP Gratuito (Gratuitous ARP)**  
Un host puede enviar un ARP anunciando su propia IP para actualizar las tablas de otros dispositivos, por ejemplo al cambiar su direccion MAC o al iniciar.

**Problemas de seguridad: ARP Spoofing**  
Un atacante puede enviar respuestas ARP falsas para asociar su MAC con la IP de otro dispositivo (ej. el gateway), interceptando el trafico (ataque Man-in-the-Middle). Las soluciones incluyen Dynamic ARP Inspection (DAI) en switches administrables.

---

## Modulo 14: Enrutamiento Entre Redes

### Resumen

El enrutamiento es el proceso mediante el cual un router determina la mejor ruta para reenviar un paquete hacia su destino. Este proceso se basa en la tabla de enrutamiento y en los protocolos de enrutamiento configurados.

### Conceptos Clave

**Proceso de decision de enrutamiento**

Cuando el router recibe un paquete:
1. Extrae la IP destino del encabezado.
2. Busca en la tabla de enrutamiento la ruta mas especifica (mayor longitud de prefijo).
3. Reenvía el paquete por la interfaz indicada.
4. Si no encuentra ninguna ruta, descarta el paquete y puede enviar un mensaje ICMP de destino inalcanzable.

**Metrica y distancia administrativa**

| Protocolo | Distancia Administrativa |
|-----------|------------------------|
| Directamente conectada | 0 |
| Estatica | 1 |
| EIGRP | 90 |
| OSPF | 110 |
| RIP | 120 |

La distancia administrativa indica la confiabilidad de la fuente de la ruta. A menor valor, mayor prioridad.

**Enrutamiento estatico**  
Configurado manualmente. Apropiado para redes pequenas o rutas especificas que no cambian.

```
Sintaxis Cisco IOS:
ip route [red-destino] [mascara] [siguiente-salto o interfaz]

Ejemplo:
ip route 192.168.2.0 255.255.255.0 10.0.0.2
```

**Enrutamiento dinamico**  
Los routers intercambian informacion de rutas automaticamente mediante protocolos. Se clasifican en:

- **Protocolos de vector de distancia:** RIP, EIGRP. Comparten la tabla de enrutamiento con vecinos.
- **Protocolos de estado de enlace:** OSPF, IS-IS. Construyen un mapa completo de la topologia.

**Ruta por defecto**  
Se usa cuando no existe una ruta especifica. Es la "ruta de ultimo recurso":

```
ip route 0.0.0.0 0.0.0.0 [siguiente-salto]
```

---

## Modulo 15: TCP y UDP

### Resumen

TCP y UDP son los dos protocolos principales de la capa de transporte (capa 4). Ambos gestionan la comunicacion entre aplicaciones, pero con diferentes caracteristicas en cuanto a confiabilidad, velocidad y control de flujo.

### Conceptos Clave

**Comparativa TCP vs UDP**

| Caracteristica | TCP | UDP |
|----------------|-----|-----|
| Orientado a conexion | Si | No |
| Confiabilidad | Si (ACK) | No |
| Control de flujo | Si | No |
| Control de congestion | Si | No |
| Velocidad | Menor | Mayor |
| Orden de entrega | Garantizado | No garantizado |
| Uso tipico | HTTP, FTP, SSH, Email | DNS, DHCP, streaming, VoIP |

**Proceso de conexion TCP — Three-Way Handshake**

```
Cliente          Servidor
  |--- SYN ------->|   (solicitud de conexion)
  |<-- SYN-ACK ----|   (confirmacion y respuesta)
  |--- ACK ------->|   (conexion establecida)
```

**Numeros de puerto**  
Los puertos identifican las aplicaciones dentro de un dispositivo. Se dividen en tres rangos:

| Rango | Tipo | Ejemplos |
|-------|------|---------|
| 0 – 1023 | Puertos bien conocidos | HTTP(80), HTTPS(443), FTP(21), SSH(22) |
| 1024 – 49151 | Puertos registrados | MySQL(3306), RDP(3389) |
| 49152 – 65535 | Puertos dinamicos/privados | Usados por clientes temporalmente |

**Control de flujo y congestion en TCP**  
TCP utiliza el mecanismo de **ventana deslizante** para controlar cuantos bytes pueden enviarse antes de recibir un ACK. Si se detecta congestion, el tamano de la ventana se reduce.

**Terminacion de conexion TCP**

```
Cliente          Servidor
  |--- FIN ------->|
  |<-- ACK --------|
  |<-- FIN --------|
  |--- ACK ------->|   (conexion cerrada)
```

---

## Modulo 16: Servicios de la Capa de Aplicacion

### Resumen

La capa de aplicacion (capa 7 del modelo OSI, capa de aplicacion en TCP/IP) proporciona los servicios con los que interactuan directamente los usuarios. Define los protocolos que permiten la comunicacion entre aplicaciones de red.

### Conceptos Clave

**Principales protocolos de aplicacion**

| Protocolo | Puerto | Funcion |
|-----------|--------|---------|
| HTTP | 80 | Transferencia de paginas web |
| HTTPS | 443 | HTTP con cifrado TLS/SSL |
| FTP | 20/21 | Transferencia de archivos |
| SSH | 22 | Acceso remoto seguro |
| Telnet | 23 | Acceso remoto sin cifrado |
| SMTP | 25 | Envio de correo electronico |
| DNS | 53 | Resolucion de nombres de dominio |
| DHCP | 67/68 | Asignacion de IPs dinamicas |
| POP3 | 110 | Descarga de correo |
| IMAP | 143 | Acceso a correo en servidor |
| SNMP | 161 | Gestion de dispositivos de red |
| NTP | 123 | Sincronizacion de tiempo |

**DNS (Domain Name System)**  
Traduce nombres de dominio legibles (www.cisco.com) en direcciones IP. El proceso de resolucion DNS es el siguiente:

1. El cliente consulta su servidor DNS local.
2. Si no tiene la respuesta en cache, el DNS local consulta un servidor raiz.
3. El servidor raiz redirige al servidor TLD (.com, .org).
4. El TLD redirige al servidor autoritativo del dominio.
5. El servidor autoritativo responde con la IP.
6. El DNS local almacena la respuesta en cache y la entrega al cliente.

**HTTP y HTTPS**  
HTTP define el formato de solicitudes y respuestas entre clientes web (navegadores) y servidores. HTTPS agrega una capa de cifrado mediante TLS, garantizando confidencialidad e integridad. Los metodos HTTP mas comunes son GET, POST, PUT y DELETE.

**Correo electronico**  
El flujo del correo electronico involucra tres protocolos:
- **SMTP:** Para enviar correos del cliente al servidor y entre servidores.
- **POP3:** Descarga los correos al cliente y los elimina del servidor.
- **IMAP:** Permite gestionar los correos directamente en el servidor sin descargarlos.

---

## Modulo 17: Utilidades de Prueba de Red

### Resumen

Las utilidades de prueba de red son herramientas de diagnostico que permiten verificar la conectividad, identificar problemas y analizar el comportamiento de la red. Son fundamentales para la solucion de problemas (troubleshooting) en cualquier infraestructura de red.

### Conceptos Clave

**ping**  
Utiliza mensajes ICMP Echo Request y Echo Reply para verificar la conectividad entre dos dispositivos. Indica si el destino es alcanzable y mide la latencia (RTT — Round Trip Time).

```
ping 192.168.1.1

Resultado:
Reply from 192.168.1.1: bytes=32 time=1ms TTL=64
Reply from 192.168.1.1: bytes=32 time=1ms TTL=64
```

**traceroute / tracert**  
Muestra la ruta completa que sigue un paquete desde el origen hasta el destino, identificando cada salto (router) y su latencia. Utiliza el campo TTL del encabezado IP, que se decrementa en cada salto hasta llegar a cero, provocando un mensaje ICMP Time Exceeded.

```
tracert 8.8.8.8   (Windows)
traceroute 8.8.8.8 (Linux/Mac)
```

**ipconfig / ifconfig / ip**  
Muestra y gestiona la configuracion de red de las interfaces del dispositivo.

```
ipconfig /all         (Windows — configuracion detallada)
ifconfig              (Linux/Mac — interfaces de red)
ip address show       (Linux moderno)
```

**netstat**  
Muestra las conexiones de red activas, puertos en escucha y estadisticas de protocolo.

```
netstat -an           (todas las conexiones con puertos numericos)
netstat -r            (tabla de enrutamiento del sistema)
```

**nslookup**  
Herramienta para consultar servidores DNS y resolver nombres de dominio o IPs.

```
nslookup www.cisco.com
nslookup 8.8.8.8
```

**Metodologia de troubleshooting**  
Para resolver problemas de red de forma sistematica se recomienda seguir el modelo OSI de abajo hacia arriba:

| Paso | Capa | Verificacion |
|------|------|-------------|
| 1 | Fisica | Cables, LEDs, conectores |
| 2 | Enlace | ping al gateway, tabla ARP |
| 3 | Red | ping a IP remota, tabla de rutas |
| 4 | Transporte | puertos abiertos, netstat |
| 5 | Aplicacion | DNS, acceso al servicio |

---

## Resumen General del Curso

| Modulo | Tema | Capa OSI |
|--------|------|----------|
| 5 | Principios de Comunicacion | Todas |
| 6 | Medios de Red | Capa 1 — Fisica |
| 7 | La Capa de Acceso | Capas 1 y 2 |
| 8 | El Protocolo de Internet | Capa 3 — Red |
| 9 | IPv4 y Segmentacion de Redes | Capa 3 — Red |
| 10 | Direccionamiento IPv6 | Capa 3 — Red |
| 11 | DHCP | Capa 7 — Aplicacion |
| 12 | Puertas de Enlace | Capa 3 — Red |
| 13 | El Proceso ARP | Capas 2 y 3 |
| 14 | Enrutamiento Entre Redes | Capa 3 — Red |
| 15 | TCP y UDP | Capa 4 — Transporte |
| 16 | Servicios de Aplicacion | Capa 7 — Aplicacion |
| 17 | Utilidades de Prueba de Red | Todas |

---

## Referencias

- Cisco Networking Academy. (2024). *Introduction to Networks (ITN) v7.0*. Cisco Systems.
- Tanenbaum, A. S., & Wetherall, D. (2011). *Computer Networks* (5th ed.). Prentice Hall.
- RFC 791 — Internet Protocol (IPv4). IETF.
- RFC 2460 — Internet Protocol Version 6 (IPv6). IETF.
- RFC 2131 — Dynamic Host Configuration Protocol. IETF.
- RFC 826 — Ethernet Address Resolution Protocol (ARP). IETF.
- RFC 793 — Transmission Control Protocol (TCP). IETF.
- RFC 768 — User Datagram Protocol (UDP). IETF.

---

*Daniel Felipe Guatibonza Suarez — Ingenieria en Telecomunicaciones — Fundacion Universitaria Compensar — 2026*
