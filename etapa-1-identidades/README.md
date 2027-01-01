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

---

## Ticket 1.2: Ordenar Nexo por áreas y crear usuarios

### Qué me pidieron
Organizar el dominio según las áreas de la empresa y dar de alta las cuentas de cinco personas.

### Conceptos
| Concepto | Qué es |
|---|---|
| Unidad organizativa (OU) | Una carpeta dentro del dominio para ordenar usuarios y equipos. Permite aplicar reglas a un área sin afectar a las demás |
| Nombre de inicio de sesión | Lo que la persona escribe para entrar, por ejemplo `NEXO\lgomez`. No se puede repetir en todo el dominio |
| SID | Número único que recibe cada cuenta al crearse. No cambia nunca, aunque cambie el nombre. Los permisos se asignan al SID |

Siguiendo con la comparación del partido: cada OU es un barrio, y el SID es el DNI de cada vecino.

### Qué hice
1. Creé la OU `Nexo` y, adentro, una por área: `Administracion`, `Operaciones`, `Sistemas` y `Ventas`.
2. Definí una **convención de nombres** para los usuarios: inicial y apellido, sin tildes ni ñ. Si ya existe, se agregan letras del nombre hasta que sea único.
3. Di de alta las cuentas, todas con una contraseña temporal que la persona tiene que cambiar al iniciar sesión. Así, solo ella conoce la definitiva:

| Persona | Área | Usuario | Cómo la creé |
|---|---|---|---|
| Laura Gómez | Ventas | `lgomez` | Interfaz gráfica |
| Martín Núñez | Administración | `mnunez` | Interfaz gráfica |
| Sofía Pereyra | Operaciones | `spereyra` | Interfaz gráfica |
| Lucas Gómez | Sistemas | `lugomez` | Interfaz gráfica |
| Diego Ramos | Operaciones | `dramos` | PowerShell |

![OU de Nexo por área](Capturas/t12-ou-por-area.png)  
*Las cuatro áreas dentro de la OU `Nexo`.*

#### El alta por PowerShell
Primero guardé la contraseña temporal en una variable, para no dejarla escrita en el comando. Después creé la cuenta con los mismos datos que pide el formulario:

```powershell
$clave = Read-Host "Contraseña temporal" -AsSecureString

New-ADUser -Name "Diego Ramos" -DisplayName "Diego Ramos" -GivenName "Diego" -Surname "Ramos" -SamAccountName "dramos" -UserPrincipalName "dramos@nexo.internal" -Path "OU=Operaciones,OU=Nexo,DC=nexo,DC=internal" -AccountPassword $clave -ChangePasswordAtLogon $true -Enabled $true
```

### Qué falló y cómo lo resolví

**1. No podía borrar una OU creada en el lugar equivocado**
- **Síntoma:** creé una OU `Sistemas` dentro de `Operaciones` por error y no me dejaba eliminarla.
- **Causa:** las OU se crean con la protección contra eliminación accidental activada.
- **Solución:** activé **Ver → Características avanzadas**, destildé la protección en la pestaña **Objeto** de esa OU y la eliminé.

**2. Dos personas con el mismo nombre de usuario**
- **Síntoma:** al crear a Lucas Gómez, Active Directory avisó que `lgomez` ya estaba en uso.
- **Causa:** ya era el usuario de Laura Gómez. Que estén en OU distintas no alcanza, porque el nombre es único en todo el dominio.
- **Solución:** usé `lugomez` y dejé escrita la regla para los próximos casos. Preferí sumar una letra y no un número, porque así se puede deducir de quién es la cuenta.

![Nombre de usuario repetido](Capturas/t12-usuario-repetido.png)  
*Active Directory no permite repetir el nombre de inicio de sesión.*

**3. No podía cambiar `mnuñez` por `mnunez`**
- **Síntoma:** Active Directory decía que `mnunez` ya existía, aunque no había otra cuenta con ese nombre.
- **Causa probable:** en sus búsquedas trata a la ñ y a la n como la misma letra, así que encontraba la cuenta que yo estaba modificando.
- **Solución:** la cambié primero a un nombre intermedio y después a `mnunez`. No la borré para crearla de nuevo, porque la cuenta nueva habría tenido otro SID.

### Cómo lo verifiqué
Con este comando listé todas las cuentas de la OU `Nexo`. Aparecen las cinco, con el usuario correcto y habilitadas:

```powershell
Get-ADUser -Filter * -SearchBase "OU=Nexo,DC=nexo,DC=internal" | Select-Object Name, SamAccountName, Enabled
```

![Alta y verificación por PowerShell](Capturas/t12-alta-powershell.png)  
*El listado antes y después de crear a Diego Ramos.*

### Qué aprendí
- **Una cuenta se renombra, no se borra y se vuelve a crear.** Los permisos y el perfil de Windows están vinculados al SID. Una cuenta nueva con el mismo nombre es otra persona para Windows: pierde los accesos y arranca con un perfil vacío.
- **Una cuenta está en una sola OU.** Si alguien cambia de área, se mueve la cuenta y conserva su usuario y su SID.
- **Las OU sirven para aplicar reglas por área.** Los permisos sobre carpetas y recursos se dan con grupos.
- **PowerShell usa verbo y sustantivo.** `Get-ADUser` consulta y `New-ADUser` crea. Si un comando no muestra nada, normalmente salió bien, pero hay que verificarlo.

---

## Ticket 1.3: Grupos para dar accesos

### Qué me pidieron
Dar los accesos por grupos y no persona por persona. Además, Laura Gómez, de Ventas, iba a cubrir unas vacaciones en Administración y necesitaba los accesos de esa área.

### Conceptos
Un **grupo de seguridad** es una lista de cuentas a la que se le dan permisos. El permiso se configura una sola vez para el grupo, y después alcanza con agregar o quitar personas.

Al principio me costó diferenciar un grupo de una OU, porque los dos parecen separar gente. Lo que me lo aclaró fue esta diferencia:

- **La OU responde "¿dónde está?".** Cada cuenta está en una sola.
- **El grupo responde "¿qué puede usar?".** Cada cuenta puede estar en muchos.

En la comparación del partido, la OU es el barrio donde vive cada vecino y los grupos son los carnets que tiene.

### Qué hice
1. Creé la OU `Grupos` dentro de `Nexo`, para no mezclar los grupos con las personas.
2. Creé cuatro grupos de seguridad de ámbito global. El prefijo `GG` significa "grupo global".
3. Agregué a cada persona según lo que necesita usar:

| Persona | OU (dónde está) | Grupos (qué puede usar) |
|---|---|---|
| Laura Gómez | `Ventas` | `GG-ListaPrecios`, `GG-Facturacion`, `GG-VPN` |
| Martín Núñez | `Administracion` | `GG-Facturacion` |
| Sofía Pereyra | `Operaciones` | `GG-Stock` |
| Diego Ramos | `Operaciones` | `GG-Stock`, `GG-VPN` |
| Lucas Gómez | `Sistemas` | `GG-Stock`, `GG-VPN` |

A Laura la agregué al grupo de Facturación y no la moví de OU, porque los permisos se dan por grupo. Como era algo temporal, al terminar alcanza con quitarla de ese grupo.

Los grupos todavía no dan acceso a nada: las carpetas compartidas las configuro en el próximo ticket, y la VPN, en la etapa 3.

![Grupos de Nexo](Capturas/t13-grupos.png)  
*Los cuatro grupos, con nombres que indican qué abre cada uno.*

### Qué cambié en el camino
Primero les había puesto a los grupos el nombre de cada área (`GG-Ventas`, `GG-Operaciones`). Coincidían con las OU y se confundían. Los renombré según el recurso al que dan acceso, y así se entiende qué permite cada uno con solo leer la lista. No los borré para crearlos de nuevo: al renombrarlos conservaron sus miembros y su SID.

### Cómo lo verifiqué
Agregué los últimos miembros con PowerShell y después listé los cuatro grupos, para comparar el resultado con la tabla:

```powershell
Add-ADGroupMember "GG-VPN" -Members lgomez, dramos
Add-ADGroupMember "GG-Stock" -Members lugomez

foreach ($g in "GG-ListaPrecios","GG-Facturacion","GG-Stock","GG-VPN") { "--- $g"; (Get-ADGroupMember $g).Name }
```

![Miembros de cada grupo](Capturas/t13-miembros-powershell.png)  
*Los miembros de cada grupo coinciden con la tabla.*

### Qué aprendí
- **Mover una cuenta de OU no le da accesos.** Los accesos los dan los grupos. La OU define qué reglas se le aplican.
- **En un cambio de puesto también hay que quitar.** Si alguien pasa a otra área, se mueve su cuenta de OU, se le dan los accesos nuevos y se le sacan los que ya no usa. Si no, se acumulan permisos que nadie controla.
- **"Miembros" y "Miembro de" no son lo mismo.** La primera pestaña muestra quién está en el grupo. La segunda, a qué otros grupos pertenece.
- **El nombre importa.** Un grupo bien nombrado hace más fácil revisar quién tiene acceso a qué.

---

## Ticket 1.4: Carpetas compartidas con permisos por grupo

### Qué me pidieron
Crear carpetas compartidas para las áreas de Nexo, de modo que cada persona entre solo a las que necesita. Para eso, primero había que unir `NEXO-FS01` al dominio, porque hasta ahora no reconocía las cuentas de Nexo.

### Conceptos
Una carpeta compartida tiene dos listas de permisos, cada una en su pestaña:

| Pestaña | Qué controla | Cuándo se aplica |
|---|---|---|
| **Compartir** (permisos del recurso compartido) | Quién entra por la red y hasta dónde puede llegar | Solo al entrar por la red (`\\NEXO-FS01\Stock`) |
| **Seguridad** (permisos NTFS) | Quién puede leer, modificar o administrar la carpeta | Siempre, por la red o desde el propio servidor |

Por la red, **las dos tienen que permitir el acceso**, y vale la más restrictiva.

También trabajé con la **herencia**: por defecto, una carpeta recibe los permisos de donde está guardada. Si la deshabilito, pasa a tener una lista propia, y lo que se guarda adentro hereda esa lista.

### Qué hice
1. Configuré `NEXO-DC01` como servidor DNS de `NEXO-FS01`, para que encuentre al controlador de dominio, y lo uní a `nexo.internal`.
2. Creé en `C:\Compartido` las carpetas `ListaPrecios`, `Facturacion` y `Stock`.
3. En **Compartir**, le di a `Todos` los permisos **Cambiar** y **Leer**. El control más preciso lo dejé en Seguridad, que se aplica siempre.
4. En **Seguridad**, deshabilité la herencia y quité al grupo `Usuarios`, que incluye a todas las cuentas del dominio.
5. Agregué el grupo de cada carpeta con el permiso **Modificar**. No di Control total, porque también permite cambiar los permisos, y eso les corresponde a los administradores.

![Quién puede abrir cada carpeta](Capturas/t14-quien-abre-que.png)  
*Las personas están en grupos, y cada carpeta le da permiso a un grupo.*

![NEXO-FS01 en el dominio](Capturas/t14-fs01-en-dominio.png)  
*`NEXO-FS01` ya es miembro de `nexo.internal`.*

![Permisos del recurso compartido](Capturas/t14-permiso-compartir.png)  
*Pestaña Compartir: por la red se puede, como máximo, leer y modificar.*

![Permisos NTFS](Capturas/t14-permiso-seguridad.png)  
*Pestaña Seguridad: solo `GG-Stock` y los administradores. `Usuarios` ya no está.*

### Qué falló y cómo lo resolví
Reproduje a propósito una falla común, para ver cómo se comportan las dos listas.

**Diego podía abrir el archivo de `Stock`, pero no guardar los cambios**
- **Síntoma:** al guardar, el archivo no se sobrescribía. En su lugar, el Bloc de notas abría la ventana "Guardar como".
- **Causa:** Diego tenía permiso para leer, pero no para modificar. En Seguridad, `GG-Stock` tenía Modificar, pero en Compartir `Todos` había quedado solo con Leer, y vale la más restrictiva.
- **Solución:** con la cuenta de administrador, volví a permitir **Cambiar** en la pestaña Compartir. Diego pudo guardar de nuevo.

![Diego no puede guardar](Capturas/t14-solo-lectura.png)  
*Diego abre el archivo, pero no puede sobrescribirlo.*

### Cómo lo verifiqué
Inicié sesión con cuentas comunes y entré por la red, a `\\NEXO-FS01`, para que se aplicaran las dos listas:

| Persona | Carpeta | Resultado |
|---|---|---|
| Laura Gómez | `ListaPrecios` | Entra |
| Diego Ramos | `ListaPrecios` | Acceso denegado |
| Diego Ramos | `Stock` | Entra y guarda cambios |
| Diego Ramos | `Facturacion` | Acceso denegado |
| Martín Núñez | `Facturacion` | Entra y guarda cambios |

![Acceso denegado](Capturas/t14-acceso-denegado.png)  
*Diego no está en `GG-Facturacion`, así que no puede entrar.*

Después consulté las dos listas con PowerShell:

```powershell
Get-SmbShareAccess -Name Stock

(Get-Acl C:\Compartido\Stock).Access | Format-Table IdentityReference, FileSystemRights, IsInherited
```

![Permisos desde PowerShell](Capturas/t14-acl-powershell.png)  
*`IsInherited` en `False` confirma que los permisos son propios de la carpeta y no heredados.*

### Qué aprendí
- **El permiso se le da al grupo, no a la persona.** Si entra alguien nuevo a Administración, lo agrego a `GG-Facturacion` y no toco la carpeta. Si se va, lo saco del grupo y no quedan accesos olvidados en otras carpetas.
- **Ante un problema de acceso hay que revisar las dos pestañas.** Que Seguridad esté bien no alcanza si Compartir es más restrictiva.
- **Las pruebas se hacen por la red y con una cuenta común.** Desde `C:` no se aplican los permisos de Compartir, y el administrador entra a todo.
- **Quitar no es lo mismo que denegar.** Si un grupo no está en la lista, no entra. Denegar bloquea aunque otro grupo de la persona lo permita, por eso conviene evitarlo salvo en casos puntuales.

---

## Ticket 1.5: Alta y baja de usuarios

### Qué me pidieron
Martín Núñez deja la empresa y lo reemplaza Carla Méndez en Administración. Había que darle a Carla su cuenta y el acceso a Facturación, y revocar los accesos de Martín.

### Conceptos
| Acción | Qué pasa con la cuenta | Cuándo se usa |
|---|---|---|
| **Deshabilitar** | No puede iniciar sesión, pero conserva su SID y sus datos. Se puede volver atrás | El mismo día de la baja |
| **Eliminar** | Se pierde el SID. Una cuenta nueva con el mismo nombre es otra cuenta para Windows | Después del plazo que define la empresa |

### Qué hice

#### Alta de Carla
1. Creé la cuenta `cmendez` en la OU `Administracion`, con una contraseña temporal que tuvo que cambiar en su primer ingreso.
2. La agregué a `GG-Facturacion`. No modifiqué la carpeta ni entré a `NEXO-FS01`, porque el permiso ya lo tiene el grupo.

![Carla en GG-Facturacion](Capturas/t15-carla-en-grupo.png)  
*Carla recibe el acceso a través del grupo.*

#### Baja de Martín
1. **Deshabilité la cuenta**, para cortar los inicios de sesión enseguida.
2. **Anoté en la descripción** la fecha de la baja y los grupos que tenía, por si hay que restaurarle el acceso.
3. **La quité de `GG-Facturacion`**, para que no recupere el acceso si alguien la habilita por error.
4. **La moví a una OU nueva, `Bajas`**, separada de las cuentas activas.

![Martín en la OU Bajas](Capturas/t15-martin-en-bajas.png)  
*La flecha hacia abajo del ícono indica que la cuenta está deshabilitada.*

### Qué falló y cómo lo resolví

**1. Eliminé la cuenta en lugar de deshabilitarla**
- **Qué pasó:** en el primer intento, eliminé la cuenta de Martín directamente.
- **Por qué es un problema:** con la cuenta se pierde el SID. Si la persona vuelve, hay que crearle otra cuenta y darle todos los accesos de nuevo. Y si hay que investigar qué hizo, los registros quedan asociados a un SID que ya no tiene dueño.
- **Solución:** creé la cuenta otra vez, con su grupo, e hice la baja con el procedimiento de arriba.

**2. Carla no llegaba a la carpeta**
- **Síntoma:** Windows decía que el nombre podía estar mal escrito o que había un problema con la red.
- **Causa:** escribí `\\NEXO\Facturacion`, con el nombre del dominio. Va el nombre del servidor que tiene la carpeta.
- **Solución:** entré a `\\NEXO-FS01\Facturacion`.

El mensaje ayuda a saber dónde buscar. "No tiene permiso" indica que se llegó a la carpeta y hay que revisar los accesos. Este otro indica que no se llegó, y hay que revisar la dirección o la red.

### Cómo lo verifiqué
| Persona | Prueba | Resultado |
|---|---|---|
| Carla Méndez | Entrar a `\\NEXO-FS01\Facturacion` y guardar un archivo | **Acceso concedido** |
| Martín Núñez | Iniciar sesión con su contraseña correcta | **Acceso revocado** |

![Carla guarda un archivo](Capturas/t15-carla-guarda.png)  
*Carla entra por la red y puede guardar cambios.*

![Cuenta deshabilitada](Capturas/t15-cuenta-deshabilitada.png)  
*Martín ya no puede iniciar sesión.*

Después revisé la baja completa con un solo comando de PowerShell:

```powershell
Get-ADUser mnunez -Properties Description, MemberOf | Format-List Name, Enabled, Description, MemberOf
```

![Control de la baja por PowerShell](Capturas/t15-baja-powershell.png)  
*Deshabilitada, con la nota de la baja y sin grupos asignados.*

### Qué aprendí
- **Primero se deshabilita y después se elimina.** El acceso se corta en el momento, pero se conserva la posibilidad de volver atrás o de investigar.
- **Los cambios de grupo se aplican al iniciar sesión.** Si agrego a alguien a un grupo mientras está trabajando, tiene que cerrar la sesión y volver a entrar.
- **Las bajas van a una OU y no a un grupo.** Un grupo sirve para dar acceso a algo, y una cuenta dada de baja no necesita ninguno.
- **Un alta o una baja termina cuando se verifica.** Hacer el cambio no alcanza: hay que probar que quien tiene que entrar entra, y que quien no, ya no puede.
