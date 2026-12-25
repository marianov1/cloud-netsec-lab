# Etapa 1: Identidades y accesos

En esta etapa centralizo las cuentas de Nexo con Active Directory y aprendo a administrar usuarios, grupos y permisos.

## Ticket 1.1: Crear el dominio de Nexo

### Qué me pidieron
Nexo tiene cuentas locales en cada PC. Me pidieron crear un dominio para administrar todas las cuentas desde un solo lugar.

Con cuentas locales, si una persona usaba 3 PCs y se va de la empresa, hay que darla de baja en cada una. Si me olvido de una, sigue teniendo acceso ahí. Con un dominio deshabilito una sola cuenta y pierde el acceso en todos los equipos unidos a él.

### Conceptos
Para entenderlo uso una comparación: el dominio es un partido, cada PC es una casa y el controlador de dominio es la municipalidad, donde está el registro de todos.

| Concepto | Qué es | En el laboratorio |
|---|---|---|
| Active Directory (AD DS) | Base de datos central con los usuarios, grupos y equipos de la empresa | El rol que instalé en `NEXO-DC01` |
| Dominio | El conjunto de usuarios, grupos y equipos que se administra en común | `nexo.internal` |
| Controlador de dominio | El servidor que guarda esa base de datos y valida los inicios de sesión | `NEXO-DC01` |
| Bosque | El contenedor más grande de Active Directory. Puede tener uno o más dominios | Uno nuevo, con un solo dominio |
| DNS | Traduce nombres a direcciones IP. Los equipos lo usan para encontrar al controlador de dominio | También en `NEXO-DC01` |

Elegí un nombre terminado en `.internal` porque esa terminación está reservada para redes privadas y no choca con ningún dominio de internet.

### Qué hice
1. Instalé el rol **Servicios de dominio de Active Directory** en `NEXO-DC01`.
2. Corregí la zona horaria del servidor, que había quedado con la de España, para que los registros de eventos tengan la hora correcta.
3. Creé un punto de control manual, para poder volver atrás si algo salía mal.
4. Promoví el servidor a controlador de dominio: bosque nuevo, dominio `nexo.internal` y servidor DNS incluido.
5. Activé la evaluación de Windows Server en `NEXO-DC01` y `NEXO-FS01`.

![Rol AD DS instalado](Capturas/t11-rol-adds-instalado.png)  
*El rol instalado. El aviso amarillo indica que todavía falta promover el servidor.*

#### Cómo activé los servidores sin exponer la red de Nexo
La evaluación se tiene que activar por internet durante los primeros 10 días, pero `Nexo-LAN` es una red privada, sin salida. Lo resolví así en cada servidor:

1. Agregué una segunda placa de red temporal, conectada al `Default Switch` de Hyper-V, que da internet a través de mi PC (NAT).
2. En la placa temporal de `NEXO-DC01`, destildé **Registrar en DNS las direcciones de esta conexión**. Si esa IP quedaba anotada, los equipos podían buscar al controlador de dominio en una dirección que después iba a dejar de existir.
3. Activé Windows con `slmgr.vbs /ato`.
4. Quité la placa temporal.

### Qué falló y cómo lo resolví
**`NEXO-DC01` no encendía**
- **Síntoma:** Hyper-V mostraba "El sistema no puede encontrar el archivo especificado".
- **Causa:** la unidad de DVD virtual seguía apuntando al ISO de instalación, que ya no estaba en esa carpeta. Hyper-V no inicia una máquina si falta un archivo que tiene conectado.
- **Solución:** en la configuración de la máquina virtual, dejé la unidad de DVD en **Ninguno**. Windows ya estaba instalado en el disco, así que el ISO no hacía falta.

![Error al iniciar la máquina virtual](Capturas/t11-error-iso.png)  
*El mensaje indica qué archivo falta y dónde lo está buscando.*

### Cómo lo verifiqué
- La pantalla de inicio de sesión del servidor pasó a mostrar el dominio **NEXO**.
- En **Usuarios y equipos de Active Directory**, `NEXO-DC01` aparece dentro de **Domain Controllers**.
- El DNS traduce el nombre del dominio a la IP del servidor. Lo comprobé otra vez después de quitar la placa temporal, para confirmar que hubiera una sola dirección:

```
nslookup nexo.internal

Nombre:  nexo.internal
Address:  192.168.10.10
```

![Inicio de sesión en el dominio](Capturas/t11-inicio-sesion-nexo.png)  
*El servidor ya inicia sesión en el dominio NEXO.*

![NEXO-DC01 en Domain Controllers](Capturas/t11-domain-controllers.png)  
*`NEXO-DC01` registrado como controlador de `nexo.internal`.*

### Qué aprendí
- **Instalar el rol y promover el servidor son pasos distintos.** Instalar el rol copia los programas. Promover crea el dominio, y recién ahí el servidor empieza a funcionar como controlador.
- **Active Directory depende del DNS.** Si el DNS no funciona, los equipos no encuentran al controlador de dominio y los inicios de sesión pueden fallar, aunque el servidor esté encendido.
- **El servidor y el dominio no son lo mismo.** `NEXO-DC01` es un equipo y `nexo.internal` es el dominio al que pertenece. Su nombre completo es `NEXO-DC01.nexo.internal`.
- **Compartir la red no alcanza para ser parte del dominio.** `NEXO-FS01` se comunica con `NEXO-DC01`, pero todavía no es miembro: primero hay que unirlo.
