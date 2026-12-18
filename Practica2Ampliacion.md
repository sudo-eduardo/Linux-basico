# 🪨 Estudio de Rocky Linux: instalación de paquetes

## 📑 Índice

- [1. Teoría](#1-teoría)
  - [1.1. Rocky Linux: características y conceptos](#11-rocky-linux-características-y-conceptos-)
  - [1.2. Gestor DNF y formato RPM](#12-gestor-dnf-y-formato-rpm-)
  - [1.3. Repositorios y configuración](#13-repositorios-y-configuración-)
  - [1.4. Búsqueda e información de paquetes](#14-búsqueda-e-información-de-paquetes-)
  - [1.5. Instalación de paquetes](#15-instalación-de-paquetes-)
  - [1.6. Actualización y eliminación de software](#16-actualización-y-eliminación-de-software-)
  - [1.7. Consultas con RPM](#17-consultas-con-rpm-)
  - [1.8. Grupos, módulos y paquetes adicionales](#18-grupos-módulos-y-paquetes-adicionales-)
  - [1.9. Verificación, problemas frecuentes y buenas prácticas](#19-verificación-problemas-frecuentes-y-buenas-prácticas-)
- [2. Práctica](#2-práctica)
  - [2.1. Instalación del SO](#21-instalación-del-so)
  - [2.2. Descarga y borrado de librerías](#22-descarga-y-borrado-de-librerías)

---

# 1. Teoría

## 1.1. Rocky Linux: características y conceptos 🪨

### ¿Qué es Rocky Linux?

Rocky Linux es una distribución GNU/Linux comunitaria, gratuita y de código abierto, diseñada para ser compatible a nivel binario con Red Hat Enterprise Linux (RHEL). Está orientada especialmente a servidores, centros de datos, servicios empresariales y entornos que necesitan una plataforma estable y de larga duración.

Rocky Linux pertenece a la familia de distribuciones basadas en RPM. Por ello, utiliza paquetes con extensión `.rpm` y herramientas como `dnf` y `rpm` para instalar, actualizar, consultar y eliminar software.

| **Característica** | **Descripción** |
|---|---|
| Compatibilidad | Busca compatibilidad con RHEL para facilitar el uso de software y procedimientos destinados a sistemas empresariales compatibles. |
| Gestión de paquetes | Utiliza RPM como formato de paquete y DNF como gestor de alto nivel. |
| Uso habitual | Servidores web, bases de datos, virtualización, servicios de red, desarrollo y sistemas empresariales. |
| Administración | La mayoría de las operaciones del sistema requieren privilegios de administrador, normalmente mediante `sudo`. |
| Soporte de software | El contenido disponible depende de la versión de Rocky Linux y de los repositorios configurados. |

### Rocky Linux frente a otras familias Linux

| **Familia** | **Ejemplos** | **Formato de paquete** | **Gestor habitual** |
|---|---|---|---|
| Red Hat | Rocky Linux, RHEL, AlmaLinux, Fedora | `.rpm` | `dnf` y `rpm` |
| Debian | Debian, Ubuntu | `.deb` | `apt` y `dpkg` |
| SUSE | openSUSE, SUSE Linux Enterprise | `.rpm` | `zypper` y `rpm` |

Los formatos `.rpm` y `.deb` no son intercambiables de forma directa. Un paquete creado para Ubuntu no debe instalarse en Rocky Linux usando `rpm`, y un paquete RPM para RHEL/Rocky no se instala con `apt`.

---

## 1.2. Gestor DNF y formato RPM 📦

### DNF: herramienta recomendada para gestionar paquetes

`dnf` es el gestor de paquetes de alto nivel utilizado en las versiones actuales de Rocky Linux. Consulta los repositorios configurados, calcula las dependencias necesarias y presenta una transacción para que el usuario la confirme.

Antes de ejecutar una transacción, DNF suele mostrar:

- Los paquetes que se instalarán, actualizarán o eliminarán.
- Las dependencias requeridas.
- El tamaño de la descarga y el espacio necesario.
- El resultado de la comprobación de firmas de los paquetes.

| **Comando** | **Descripción general** | **Opciones / modificadores** | **Ejemplo y resultado** |
|---|---|---|---|
| `dnf` | Gestor de paquetes de alto nivel para consultar repositorios e instalar software. | `--help` → Muestra la ayuda.<br>`-y` → Responde automáticamente «sí» a las confirmaciones. Úsalo solo cuando sepas qué cambios se aplicarán. | `sudo dnf install curl`<br>(Busca e instala `curl` y sus dependencias). |
| `rpm` | Herramienta de bajo nivel para consultar, verificar, instalar o retirar paquetes RPM. | `-q` → Consulta paquetes.<br>`-i` → Instala un RPM.<br>`-U` → Instala o actualiza un RPM.<br>`-e` → Elimina un paquete. | `rpm -q bash`<br>(Muestra la versión instalada de Bash). |

**Regla práctica:** utiliza `dnf` para las operaciones normales. Usa `rpm` cuando necesites consultar metadatos o trabajar directamente con un RPM local sin resolver dependencias.

### Repositorio, paquete y dependencia

- **Paquete:** archivo que contiene programas, bibliotecas, metadatos e instrucciones de instalación. En Rocky Linux suele terminar en `.rpm`.
- **Repositorio:** fuente organizada de paquetes, normalmente un servidor web o un medio local, junto con metadatos para que DNF pueda buscar versiones y dependencias.
- **Dependencia:** otro paquete o biblioteca que el software necesita para funcionar.
- **Transacción:** conjunto de cambios que DNF ejecutará como una operación, por ejemplo instalar el paquete solicitado y sus dependencias.

---

## 1.3. Repositorios y configuración 🗃️

### Repositorios habituales

Los repositorios oficiales ofrecen paquetes construidos y publicados para una versión concreta de Rocky Linux. Sus nombres y contenido pueden variar según la versión y la arquitectura.

| **Repositorio / término** | **Función** |
|---|---|
| BaseOS | Componentes fundamentales del sistema operativo. |
| AppStream | Aplicaciones, herramientas de usuario y componentes que pueden ofrecer distintas versiones o flujos, según la versión del sistema. |
| CRB | Repositorio de componentes adicionales, a menudo requerido como fuente de dependencias para otros repositorios. El nombre o el método para habilitarlo puede variar según la versión. |
| EPEL | Repositorio comunitario de paquetes adicionales para sistemas compatibles con Enterprise Linux. No forma parte de los repositorios base de Rocky Linux. |

Los archivos de configuración de repositorios suelen encontrarse en `/etc/yum.repos.d/` y utilizan la extensión `.repo`. En ellos pueden definirse la URL, el nombre, el estado de habilitación y las opciones de verificación.

| **Comando** | **Descripción general** | **Opciones / modificadores** | **Ejemplo y resultado** |
|---|---|---|---|
| `dnf repolist` | Lista los repositorios habilitados. | `--all` → Incluye repositorios habilitados y deshabilitados. | `dnf repolist --all`<br>(Muestra los repositorios conocidos y su estado). |
| `dnf config-manager` | Administra opciones y repositorios de DNF. Puede requerir el complemento `dnf-plugins-core`. | `--set-enabled ID` → Habilita el repositorio indicado.<br>`--set-disabled ID` → Lo deshabilita. | `sudo dnf config-manager --set-enabled crb`<br>(Habilita CRB cuando está disponible con ese identificador). |
| `dnf makecache` | Descarga o actualiza los metadatos de los repositorios habilitados. | — | `sudo dnf makecache`<br>(Prepara la caché para consultas e instalaciones). |
| `dnf clean` | Elimina datos en caché de DNF. | `packages` → Elimina paquetes descargados en caché.<br>`all` → Limpia todos los datos en caché. | `sudo dnf clean all`<br>(Borra metadatos y otros datos almacenados en caché). |

> **Importante:** no añadas repositorios de otra distribución o de una versión diferente de Rocky Linux sin comprobar su compatibilidad. Un repositorio inadecuado puede reemplazar bibliotecas o paquetes esenciales y dejar el sistema en un estado inconsistente.

---

## 1.4. Búsqueda e información de paquetes 🔎

Antes de instalar, es buena práctica comprobar el nombre del paquete, su descripción, la versión disponible y el repositorio que lo proporciona.

| **Comando** | **Descripción general** | **Opciones / modificadores** | **Ejemplo y resultado** |
|---|---|---|---|
| `dnf search TÉRMINO` | Busca paquetes cuyo nombre o descripción coincidan con el término. | Admite palabras parciales. | `dnf search nginx`<br>(Busca paquetes relacionados con Nginx). |
| `dnf info PAQUETE` | Muestra información detallada de un paquete disponible o instalado. | — | `dnf info nginx`<br>(Muestra resumen, versión, arquitectura y repositorio). |
| `dnf list` | Lista paquetes instalados o disponibles. | `installed` → Solo los instalados.<br>`available` → Solo los disponibles. | `dnf list installed`<br>(Muestra los paquetes instalados reconocidos por DNF). |
| `dnf provides RUTA_O_ARCHIVO` | Busca qué paquete proporciona un archivo o una ruta. | Puede usarse con una ruta completa o un patrón. | `dnf provides '*/semanage'`<br>(Busca el paquete que proporciona el ejecutable `semanage`). |
| `dnf repoquery` | Consulta metadatos de paquetes en repositorios. | Puede requerir `dnf-plugins-core`. | `dnf repoquery --info nginx`<br>(Consulta metadatos disponibles para Nginx). |

Los nombres de paquetes no siempre coinciden con el nombre del comando que se ejecuta. Por ejemplo, un servicio o una herramienta puede formar parte de un paquete con otro nombre; `dnf provides` ayuda a localizarlo.

---

## 1.5. Instalación de paquetes 💿

### Instalar desde los repositorios configurados

La forma recomendada de instalar un paquete disponible en los repositorios es:

```bash
sudo dnf install nombre-paquete
```

Ejemplo:

```bash
sudo dnf install curl
```

DNF busca el paquete y sus dependencias, muestra la transacción propuesta y pide confirmación. Escribe `y` para continuar. Para aceptar automáticamente la confirmación se puede añadir `-y`:

```bash
sudo dnf install -y curl
```

La opción `-y` no comprueba si la selección es apropiada: evita la pregunta de confirmación, por lo que conviene revisar el comando y los repositorios antes de usarla.

### Instalar varios paquetes

Se pueden indicar varios nombres en una sola operación:

```bash
sudo dnf install curl wget vim
```

DNF resolverá sus dependencias y las instalará como una única transacción.

### Instalar un archivo RPM local

Si ya se dispone de un archivo RPM, DNF puede instalarlo desde una ruta local y buscar dependencias en los repositorios habilitados:

```bash
sudo dnf install ./paquete.rpm
```

Por ejemplo:

```bash
sudo dnf install ./herramienta-1.0-1.el9.x86_64.rpm
```

El nombre es solo ilustrativo: antes de usar un RPM descargado, comprueba que corresponda a la versión de Rocky Linux y a la arquitectura del equipo.

También se puede instalar mediante RPM directamente:

```bash
sudo rpm -Uvh paquete.rpm
```

`rpm` no descarga ni resuelve automáticamente las dependencias. Si faltan, la instalación puede fallar. En general, prefiere `dnf install ./paquete.rpm`.

### Instalación desde una fuente externa

Cuando un proveedor distribuye software en un repositorio propio, utiliza sus instrucciones oficiales para la versión concreta de Rocky Linux. Comprueba que:

1. El repositorio es del proveedor esperado y está diseñado para Rocky Linux o una plataforma compatible.
2. Se utiliza una conexión HTTPS cuando corresponda.
3. La clave GPG se obtiene de una fuente oficial y se comprueba su procedencia.
4. El repositorio no mezcla paquetes de versiones distintas.

Evita descargar un RPM de un sitio no verificado o desactivar la comprobación GPG para forzar su instalación.

---

## 1.6. Actualización y eliminación de software 🔄

| **Comando** | **Descripción general** | **Opciones / modificadores** | **Ejemplo y resultado** |
|---|---|---|---|
| `dnf check-update` | Comprueba si hay actualizaciones disponibles. | El código de salida puede indicar que existen actualizaciones; no significa necesariamente que haya ocurrido un error. | `sudo dnf check-update`<br>(Consulta los repositorios para detectar actualizaciones). |
| `dnf upgrade` | Actualiza los paquetes instalados a versiones disponibles. | `--refresh` → Actualiza primero los metadatos de repositorios. | `sudo dnf upgrade --refresh`<br>(Actualiza metadatos e instala las actualizaciones disponibles). |
| `dnf upgrade PAQUETE` | Actualiza un paquete concreto y las dependencias necesarias. | — | `sudo dnf upgrade curl`<br>(Actualiza `curl` si hay una versión posterior disponible). |
| `dnf remove PAQUETE` | Desinstala un paquete y gestiona las dependencias que queden sin uso según la transacción. | DNF muestra los paquetes que se eliminarán para confirmación. | `sudo dnf remove curl`<br>(Propone retirar `curl` y los componentes necesarios). |
| `dnf autoremove` | Elimina dependencias instaladas automáticamente que ya no se necesitan. | Revisa la lista propuesta antes de confirmar. | `sudo dnf autoremove`<br>(Busca dependencias huérfanas que puedan retirarse). |
| `dnf history` | Muestra el historial de transacciones de DNF. | `info ID` → Detalla una transacción.<br>`undo ID` → Intenta deshacerla. | `sudo dnf history`<br>(Muestra operaciones recientes de paquetes). |

### Actualización del sistema y reinicio

Una actualización puede incluir el kernel, bibliotecas o servicios. Lee el resumen de DNF y sigue las recomendaciones del proveedor. Si se ha instalado un kernel nuevo, el sistema normalmente lo utilizará después de reiniciar:

```bash
sudo dnf upgrade --refresh
sudo reboot
```

No es necesario reiniciar después de cada instalación de paquete. Reinicia cuando se haya actualizado un componente que lo requiera o durante una ventana de mantenimiento apropiada.

---

## 1.7. Consultas con RPM 🧾

`rpm` es útil para consultar los paquetes instalados y los metadatos de un archivo `.rpm`.

| **Comando** | **Descripción general** | **Opciones / modificadores** | **Ejemplo y resultado** |
|---|---|---|---|
| `rpm -q PAQUETE` | Comprueba si un paquete está instalado y muestra su versión. | `-a` → Consulta todos los paquetes instalados. | `rpm -q bash`<br>(Muestra la versión instalada de Bash). |
| `rpm -qi PAQUETE` | Muestra información del paquete instalado. | — | `rpm -qi bash`<br>(Muestra descripción, versión, fecha y otros metadatos). |
| `rpm -ql PAQUETE` | Lista los archivos instalados por un paquete. | — | `rpm -ql bash`<br>(Muestra las rutas que pertenecen al paquete). |
| `rpm -qf ARCHIVO` | Indica qué paquete instalado posee un archivo. | La ruta del archivo debe existir en el sistema. | `rpm -qf /bin/bash`<br>(Identifica el paquete propietario de esa ruta). |
| `rpm -qa` | Lista todos los paquetes instalados en la base de datos RPM. | Se puede combinar con herramientas de filtrado como `grep`. | `rpm -qa \| grep -i nginx`<br>(Filtra la lista para encontrar paquetes cuyo nombre contenga `nginx`). |
| `rpm -K ARCHIVO.rpm` | Comprueba la firma y la integridad del archivo RPM según las claves disponibles. | El resultado depende de que la clave pública de confianza esté instalada. | `rpm -K paquete.rpm`<br>(Verifica el paquete con las claves RPM configuradas). |

La base de datos de RPM registra los paquetes instalados. No borres ni modifiques manualmente sus archivos internos para desinstalar software; utiliza `dnf remove` o, en casos concretos, `rpm -e`.

---

## 1.8. Grupos, módulos y paquetes adicionales 🧰

### Grupos de paquetes

DNF puede instalar conjuntos de paquetes asociados a una función, como herramientas de desarrollo. Los nombres disponibles dependen de los repositorios y de la versión.

| **Comando** | **Descripción general** | **Ejemplo y resultado** |
|---|---|---|
| `dnf group list` | Muestra los grupos disponibles. | `dnf group list`<br>(Lista los grupos que se pueden instalar). |
| `dnf group info "NOMBRE"` | Muestra los paquetes incluidos o asociados a un grupo. | `dnf group info "Development Tools"`<br>(Consulta el contenido del grupo, si está disponible). |
| `dnf group install "NOMBRE"` | Instala un grupo de paquetes. | `sudo dnf group install "Development Tools"`<br>(Instala las herramientas de desarrollo incluidas en el grupo). |

### Módulos y flujos de aplicaciones

Algunas versiones de Rocky Linux ofrecen módulos de AppStream con distintos flujos de aplicaciones. Un flujo puede proporcionar una versión concreta y dependencias asociadas. La disponibilidad de módulos y los comandos para administrarlos dependen de la versión principal; no todos los lanzamientos ofrecen el mismo comportamiento.

En un sistema que admita módulos, consulta primero la ayuda y los flujos disponibles:

```bash
dnf module list
dnf module info nombre
```

No habilites un flujo sin revisar qué versión ofrece y cómo afectará a los paquetes ya instalados.

### EPEL y otros repositorios de terceros

EPEL (Extra Packages for Enterprise Linux) aporta paquetes comunitarios adicionales. No es un repositorio base de Rocky Linux. Antes de habilitarlo, consulta las instrucciones oficiales de EPEL para tu versión de Rocky Linux; puede ser necesario habilitar CRB u otro repositorio compatible.

Después de configurar correctamente la fuente, se instala un paquete de la misma manera que cualquier otro:

```bash
sudo dnf install nombre-paquete
```

Instala únicamente repositorios que necesites y mantén controlados sus orígenes, claves y actualizaciones.

---

## 1.9. Verificación, problemas frecuentes y buenas prácticas ✅

### Comprobar que la instalación funcionó

Después de instalar, puedes consultar el paquete, comprobar qué archivos instaló y verificar si el programa responde:

```bash
rpm -q nombre-paquete
rpm -ql nombre-paquete
nombre-del-programa --version
```

No todos los programas implementan la opción `--version`. Si no existe, consulta la página de manual o la documentación del paquete.

Para comprobar un servicio instalado, consulta primero su nombre y después revisa su estado con systemd:

```bash
sudo systemctl status nombre-servicio
```

Instalar un paquete que incluye un servicio no siempre lo inicia ni lo habilita automáticamente. Sigue la documentación del paquete antes de ejecutar `systemctl enable` o `systemctl start`.

### Problemas habituales

| **Problema** | **Causa posible** | **Qué comprobar** |
|---|---|---|
| No se encuentra el paquete | Nombre incorrecto, repositorio deshabilitado o paquete no disponible para esa versión. | Usa `dnf search`, `dnf repolist` y comprueba la versión de Rocky Linux. |
| No hay conectividad con el repositorio | Problemas de red, DNS, proxy o URL del repositorio. | Comprueba la conexión, resolución DNS y configuración en `/etc/yum.repos.d/`. |
| Dependencias no disponibles | RPM para otra versión, arquitectura o distribución, o repositorio necesario deshabilitado. | Comprueba la compatibilidad del paquete y evita forzar la instalación. |
| Firma GPG no válida o desconocida | Clave ausente, paquete modificado o repositorio mal configurado. | Confirma el origen y la huella de la clave con documentación oficial. |
| Transacción bloqueada | Otra operación de DNF/RPM puede estar activa. | Espera a que termine el proceso administrador; no elimines archivos de bloqueo a ciegas. |

### Buenas prácticas

- Utiliza repositorios oficiales o proveedores de confianza para la versión de Rocky Linux instalada.
- Actualiza los metadatos e instala con DNF, que gestiona las dependencias.
- Lee el resumen de la transacción antes de confirmar, especialmente si propone eliminar paquetes.
- Comprueba la arquitectura y la versión de destino de un RPM descargado.
- Mantén activa la verificación GPG; no la desactives para instalar un paquete dudoso.
- Registra los cambios de repositorio y realiza actualizaciones en momentos adecuados para el servicio.
- En servidores, prueba cambios importantes en un entorno de pruebas y conserva una estrategia de copia de seguridad.

---

# 2. Práctica

Esta parte muestra la aplicación práctica de la instalación de Rocky Linux y de la administración básica de paquetes en el sistema.

## 2.1. Instalación del SO

**Objetivo:** realizar la partición manual del disco, configurar las cuentas administrativas y de usuario, y dejar preparado Rocky Linux 10.3 para su uso.

Las contraseñas utilizadas durante la instalación son:

- Contraseña de `root`: `peque1234`
- Contraseña del usuario `usuario`: `usuario`

### Creación de las particiones

![Particionado manual de Rocky Linux](img/Creacion%20de%20particiones.png)

En esta pantalla se eligió el particionado manual con el disco `sda` de 20 GiB. Se configuraron las particiones `/home`, `/`, `swap` y `BIOS Boot`, asignando 9 GiB a `/home`, 9 GiB a `/`, 1,99 GiB a `swap` y 2 MiB a la partición `BIOS Boot`. Para la partición `/` se seleccionó el formato del sistema de archivos, se marcó la opción de reformatear y se dejó como nombre `sda2`. Después se revisó el espacio disponible y se continuó con el botón **Hecho**.

### Creación de la cuenta de root

![Configuración de la cuenta de root](img/Creacion%20Root.png)

En el apartado **Cuenta de root** se activó la cuenta, se introdujo `peque1234` como contraseña administrativa y se confirmó en el campo **Confirmar**. La confirmación indicaba que la contraseña era válida. No se marcó el acceso SSH directo con root. La contraseña utilizada para esta cuenta es `peque1234`.

### Creación del usuario

![Configuración del usuario](img/Crear%20usuario.png)

En la pantalla **Crear usuario** se escribió `usuario` como nombre completo y como nombre de usuario. Se añadió al usuario al grupo administrativo `wheel`, se introdujo la contraseña `usuario` y se confirmó el mismo valor. Finalmente se pulsó **Avanzado** y se continuó con el proceso de instalación mediante **Hecho**.

## 2.2. Descarga y borrado de librerías

**Objetivo:** comprobar el uso de DNF para instalar el paquete `wget`, consultar su versión, eliminarlo y revisar el historial de comandos realizados.

![Instalación y borrado de wget](img/Instalacion%20y%20borrado%20wget.png)

En primer lugar se ejecutó `sudo dnf check-update` para comprobar si existían actualizaciones disponibles en los repositorios configurados antes de trabajar con el paquete. A continuación se utilizó `sudo dnf install wget -y`, que permite que DNF busque el paquete `wget`, resuelva sus dependencias e instale todo lo necesario; la opción `-y` acepta automáticamente la confirmación de la instalación.

Después se escribió `wget --version` para comprobar que la instalación se había realizado correctamente y conocer la versión disponible del programa. Para desinstalar la biblioteca se ejecutó `sudo dnf remove wget -y`; este comando utiliza DNF para retirar el paquete `wget` y la opción `-y` confirma automáticamente el borrado. Por último se volvió a ejecutar `history`, con el que se muestra el historial de los cinco comandos utilizados en el terminal.

---

<sub>Fin del estudio · Rocky Linux y gestión de paquetes</sub>
