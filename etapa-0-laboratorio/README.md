# Etapa 0: Laboratorio y GitHub

En esta etapa preparo las herramientas base del portfolio: Git y GitHub para documentar mi trabajo, y Hyper-V para el laboratorio (hipervisor, conmutadores virtuales y direccionamiento IP).

## Preparación (tickets 0.1 a 0.4)

| Ticket | Qué hice |
|---|---|
| 0.1 | Aseguré mi cuenta de GitHub con doble factor (2FA) y configuré Git para no exponer mi correo personal |
| 0.2 | Creé y publiqué este repositorio |
| 0.3 | Escribí el README principal con el escenario de la empresa |
| 0.4 | Activé Hyper-V, el hipervisor donde corre el laboratorio |

---

## Ticket 0.5: Conmutadores virtuales de Hyper-V

### Qué me pidieron
Preparar la red del laboratorio en Hyper-V antes de instalar los servidores de Nexo, y documentar para qué sirve cada tipo de conmutador.

### Los tres tipos de conmutador (y cuál uso para qué)
Un conmutador virtual es un switch que crea y administra el hipervisor. Las VMs se "enchufan" a él con su adaptador de red virtual.

| Tipo | Quién se comunica | Uso en el laboratorio |
|---|---|---|
| Externo | VMs, el host y la red física (internet) | `Externo-Internet`: para que una VM pueda salir a internet (por ejemplo, para actualizaciones) |
| Interno | VMs y el host, sin salida a la red física | No lo uso por ahora |
| Privado | Solo las VMs entre sí | `Nexo-LAN`: la red interna de la empresa |

![Comparación de los tipos de conmutador](Capturas/t05-diagrama-conmutadores.png)  
*Cómo cambia la conexión sin Hyper-V y con cada tipo de conmutador.*

Decidí diseñar la red de adentro hacia afuera: primero una red aislada para Nexo y, aparte, una salida a internet para cuando haga falta. La LAN de Nexo va en un conmutador privado porque más adelante voy a tener un servidor con DHCP. Si quedara en la misma red que mi router, los dos responderían a los pedidos de IP (DHCP no autorizado) y podría dejar sin internet a los equipos de mi casa.

### Qué hice
1. En el Administrador de Hyper-V → **Administrador de conmutadores virtuales**, creé un conmutador **privado** llamado `Nexo-LAN`.
2. Creé un conmutador **externo** llamado `Externo-Internet`, asociado a la placa de red física por cable (Realtek PCIe GbE).
3. Dejé tildada la opción **"Permitir que el sistema operativo de administración comparta este adaptador de red"**. Sin ella, la placa física queda solo para las VMs y el host se queda sin red.
4. Dejé sin tildar el **Id. de VLAN** (las VLAN las veo en la etapa 2).

![Administrador de conmutadores virtuales](Capturas/t05-conmutadores-hyperv.png)  
*Los dos conmutadores creados, con `Nexo-LAN` configurado como red privada.*

### Cómo lo verifiqué
- En **Conexiones de red** (`ncpa.cpl`) apareció el adaptador **vEthernet (Externo-Internet)**, conectado. No apareció ningún vEthernet para `Nexo-LAN`, como corresponde a un conmutador privado.
- Con `ipconfig` en PowerShell vi que la IP de mi PC ya no está en la placa física, sino en **vEthernet (Externo-Internet)**.
- Con `Get-VMSwitch` (PowerShell como administrador) se listan los conmutadores con su tipo.

![Conexiones de red del host](Capturas/t05-ncpa-vethernet.png)  
*El host tiene un adaptador vEthernet para `Externo-Internet` y ninguno para `Nexo-LAN`.*

### Qué aprendí
- **El recorrido de la red cambió.** Antes: Windows → placa física → router → internet. Ahora: Windows → vEthernet → conmutador virtual → placa física (sin IP, como uplink) → router → internet.
- **Por qué pasa:** al activar Hyper-V, Windows corre arriba del hipervisor, como una partición más. La placa física pasa a ser del conmutador externo, y Windows se conecta a él con un adaptador virtual, igual que las VMs.
- **El aislamiento importa:** un conmutador externo pone a las VMs en la misma red que mi casa. Por eso la LAN de Nexo va en un conmutador privado.

---

## Ticket 0.6: Dos servidores que se comunican por la red interna

### Qué me pidieron
Crear los dos primeros servidores de Nexo, conectarlos a la red interna, asignarles una IP y comprobar que se comunican entre sí.

### Conceptos
| Dato | Qué es | Qué usé en el laboratorio |
|---|---|---|
| Dirección IP | Identifica a cada equipo dentro de una red | Una IP fija para cada servidor |
| Máscara de subred | Indica qué parte de la IP corresponde a la red y qué parte al equipo | `255.255.255.0` |
| Puerta de enlace | La IP del router, que permite salir hacia otra red | Vacía: la red de Nexo todavía no tiene router |
| DNS | Traduce nombres a direcciones IP | Vacío: Nexo todavía no tiene un servidor DNS |

### Qué hice
1. Creé dos máquinas virtuales de generación 2, con 4 GB de memoria dinámica, 2 procesadores virtuales y un disco de 60 GB, conectadas al conmutador privado `Nexo-LAN`.
2. Instalé **Windows Server 2022** (experiencia de escritorio) en las dos y les cambié el nombre.
3. Les configuré una IP fija:

| Servidor | Función futura | IP | Máscara |
|---|---|---|---|
| `NEXO-DC01` | Controlador de dominio | `192.168.10.10` | `255.255.255.0` |
| `NEXO-FS01` | Servidor de archivos | `192.168.10.20` | `255.255.255.0` |

Las IP son fijas porque un servidor tiene que estar siempre en la misma dirección para que los demás equipos lo encuentren.

![Topología del laboratorio](Capturas/t06-topologia-nexo.png)  
*La red de Nexo, aislada de la red de casa.*

### Qué falló y cómo lo resolví

**1. Perdí la primera instalación de `NEXO-DC01`**
- **Síntoma:** la máquina virtual dejó de iniciar Windows y no encontraba ningún sistema operativo.
- **Causa:** Hyper-V había creado un punto de control automático al encenderla por primera vez, antes de instalar Windows. Al volver a iniciarla, apareció un cartel que ofrecía revertir a ese punto y lo elegí por error. La máquina volvió a ese momento, con el disco vacío.
- **Solución:** como era un entorno de prueba y no tenía datos, eliminé la máquina virtual y la creé de nuevo.
- **Prevención:** en cada máquina virtual nueva desactivo los puntos de control automáticos antes de encenderla por primera vez. Los manuales quedan disponibles para usarlos a propósito antes de un cambio.

**2. El ping no respondía**
- **Síntoma:** los dos servidores estaban en la misma red, pero el ping de `NEXO-DC01` a `NEXO-FS01` daba "Tiempo de espera agotado para esta solicitud".
- **Diagnóstico:** descarté el DNS, porque estaba usando la IP directamente y no había ningún nombre que traducir. El mensaje indicaba que no llegaba respuesta, así que revisé el firewall del servidor de destino.
- **Causa:** la regla de entrada que permite el ping (petición eco, ICMPv4) estaba deshabilitada.
- **Solución:** habilité esa regla en los dos servidores, porque cada uno tiene su propio firewall. No apagué el firewall: solo permití lo que necesitaba.

### Cómo verifiqué la comunicación entre los servidores
Con las reglas del firewall ya habilitadas, repetí el `ping` desde cada servidor hacia el otro. En los dos sentidos: 4 paquetes enviados, 4 recibidos, 0% perdidos. Eso confirma que las IP, la máscara y el conmutador `Nexo-LAN` están bien configurados.

![Ping de NEXO-DC01 a NEXO-FS01](Capturas/t06-ping-dc01-a-fs01.png)  
*Ping de `NEXO-DC01` a `NEXO-FS01`.*

![Ping de NEXO-FS01 a NEXO-DC01](Capturas/t06-ping-fs01-a-dc01.png)  
*Ping de `NEXO-FS01` a `NEXO-DC01`.*

### Qué aprendí
- **Misma máscara no significa misma red.** La máscara indica qué parte de la IP hay que comparar. Dos equipos están en la misma red si esa parte es igual.
- **El ping no usa puertos.** Usa ICMP, por eso la regla del firewall habla de ICMPv4 y no de un número de puerto.
- **El texto del error orienta el diagnóstico.** No es lo mismo que no llegue respuesta a que el equipo no se encuentre en la red.
- **Un punto de control no es un backup.** Revertir descarta todo lo que se hizo después.
