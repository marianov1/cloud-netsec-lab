# Etapa 0: Laboratorio y GitHub

En esta etapa preparo las herramientas base del portfolio: Git y GitHub para documentar mi trabajo, y Hyper-V para el laboratorio (hipervisor, conmutadores virtuales y direccionamiento IP).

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

Decidí diseñar la red de adentro hacia afuera: primero una red aislada para Nexo y, aparte, una salida a internet para cuando haga falta. La LAN de Nexo va en un conmutador privado porque más adelante voy a tener un servidor con DHCP. Si quedara en la misma red que mi router, los dos responderían a los pedidos de IP (DHCP no autorizado) y podría dejar sin internet a los equipos de mi casa.

### Qué hice
1. En el Administrador de Hyper-V → **Administrador de conmutadores virtuales**, creé un conmutador **privado** llamado `Nexo-LAN`.
2. Creé un conmutador **externo** llamado `Externo-Internet`, asociado a la placa de red física por cable (Realtek PCIe GbE).
3. Dejé tildada la opción **"Permitir que el sistema operativo de administración comparta este adaptador de red"**. Sin ella, la placa física queda solo para las VMs y el host se queda sin red.
4. Dejé sin tildar el **Id. de VLAN** (las VLAN las veo en la etapa 2).

### Cómo lo verifiqué
- En **Conexiones de red** (`ncpa.cpl`) apareció el adaptador **vEthernet (Externo-Internet)**, conectado. No apareció ningún vEthernet para `Nexo-LAN`, como corresponde a un conmutador privado.
- Con `ipconfig` en PowerShell vi que la IP de mi PC ya no está en la placa física, sino en **vEthernet (Externo-Internet)**.
- Con `Get-VMSwitch` (PowerShell como administrador) se listan los conmutadores con su tipo.

### Qué aprendí
- **El recorrido de la red cambió.** Antes: Windows → placa física → router → internet. Ahora: Windows → vEthernet → conmutador virtual → placa física (sin IP, como uplink) → router → internet.
- **Por qué pasa:** al activar Hyper-V, Windows corre arriba del hipervisor, como una partición más. La placa física pasa a ser del conmutador externo, y Windows se conecta a él con un adaptador virtual, igual que las VMs.
- **El aislamiento importa:** un conmutador externo pone a las VMs en la misma red que mi casa. Por eso la LAN de Nexo va en un conmutador privado.

### Capturas
![Conmutadores creados en Hyper-V](Capturas/t05-conmutadores-hyperv.png)

![Adaptador vEthernet en Conexiones de red](Capturas/t05-ncpa-vethernet.png)

![Diagrama de los conmutadores](Capturas/t05-diagrama-conmutadores.png)
