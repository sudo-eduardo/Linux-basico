# 🐧 Manual de referencia técnica GNU/Linux

> **Guía completa de administración y uso diario de GNU/Linux**
>
> Resumen estructurado por comandos, opciones y ejemplos prácticos.

## 📑 Índice

- [1. Primeros pasos y control del sistema](#1-primeros-pasos-control-de-sesión-y-sistema)
- [2. Ayuda e historial](#2-sistema-de-ayuda-e-historial)
- [3. Ficheros, directorios e ínodos](#3-gestión-de-ficheros-directorios-e-ínodos)
- [4. Visualización, edición y texto](#4-visualización-edición-y-filtros-de-texto)
- [5. Búsqueda y compresión](#5-búsqueda-empaquetado-y-compresión)
- [6. Permisos, usuarios y seguridad](#6-permisos-propietarios-usuarios-grupos-y-seguridad-ssh)
- [7. Diagnóstico del sistema](#7-diagnóstico-del-sistema-discos-red-y-servicios)
- [8. Paquetes y repositorios](#8-gestión-de-paquetes-y-repositorios)

---

## 1. Primeros Pasos, Control de Sesión y Sistema 🚀

### Sesión, terminal e identidad

| **Comando** | **Descripción general** | **Opciones / modificadores** | **Ejemplo y resultado** |
|---|---|---|---|
|clear|Limpia el contenido visible<br>de la pantalla de la<br>terminal.|-x →Limpia la pantalla manteniendo<br>el buffer de desplazamiento<br>(scrollback).|clear(Limpia la terminal<br>dejando el cursor en la esquina<br>superior izquierda).|
|pwd|Imprime la ruta absoluta<br>del directorio de trabajo<br>actual.|-P →Muestra la ruta física real<br>resolviendo todos los enlaces<br>simbólicos.<br>-L →Muestra la ruta lógica<br>incluyendo enlaces simbólicos.|pwd(Muestra<br>/home/usuario/documento<br>s).|
|whoami|Muestra el nombre del<br>usuario con el que se está<br>ejecutando la sesión<br>actual.|--help →Muestra la ayuda rápida<br>del comando.<br>--version →Muestra la información<br>de versión.|whoami(Devuelve<br>root o el<br>nombre de usuario activo).|
|tty|Muestra el nombre de<br>archivo del terminal<br>conectado a la entrada<br>estándar.|-s/<br>--silent →Modo silencioso,<br>no imprime nada, solo devuelve<br>código de estado.|tty(Devuelve<br>/dev/pts/0<br>identificando la pseudo-<br>terminal activa).|
|who|Lista los usuarios que han<br>iniciado sesión<br>actualmente en el<br>sistema.|-b →Muestra la fecha y hora del<br>último arranque del sistema.<br>-H →Muestra encabezados en las<br>columnas de salida.<br>-a →Muestra toda la información<br>combinada de los usuarios.|who -H(Muestra nombres de<br>usuario, terminales, fecha de<br>entrada y encabezados).|
|last|Muestra el historial de las<br>últimas conexiones de<br>usuarios y reinicios del<br>sistema.|-n N →Limita la salida a las últimas<br>N líneas del registro.<br>-x →Muestra bajadas del sistema y<br>cambios en niveles de ejecución.|last -n 5(Muestra las 5<br>conexiones y reinicios más<br>recientes).|

### Fecha, calendario y control de la sesión y del equipo

| **Comando** | **Descripción general** | **Opciones / modificadores** | **Ejemplo y resultado** |
|---|---|---|---|
|date|Muestra o establece la<br>fecha y hora actual del<br>sistema.|-u →Muestra la fecha/hora en<br>horario UTC (Tiempo Universal<br>Coordinado).<br>+%Y-%m-%d →Formatea la salida<br>según la máscara especificada.|date +%Y-%m-%d(Devuelve<br>la fecha actual en formato<br>2026-12-02).|
|cal|Despliega un calendario<br>en la terminal.|-y →Muestra el calendario completo<br>del año actual.<br>-3 →Muestra el mes anterior, el<br>actual y el siguiente.<br>-j →Muestra días julianos.|cal -3(Visualiza en pantalla<br>tres meses consecutivos).|
|passwd|Modifica o actualiza la<br>contraseña de acceso de<br>un usuario.|-l →Bloquea la contraseña del<br>usuario (deshabilita acceso).<br>-u →Desbloquea la cuenta del<br>usuario.<br>-S →Muestra el estado de la<br>contraseña de la cuenta.|passwd(Solicita la clave<br>actual y la clave nueva dos<br>veces para cambiarla).|
|exit|Cierra la sesión del<br>intérprete de comandos<br>(shell) actual o la conexión<br>SSH.|N →Retorna opcionalmente el código<br>de salida numérico N al proceso<br>padre.|exit(Finaliza la terminal<br>activa o cierra la conexión en<br>remoto).|
|shutdown|Controla el apagado,<br>detención o reinicio<br>programado del equipo.|-r →Reinicia el sistema operativo.<br>-h →Apaga y detiene el equipo.<br>-c →Cancela una orden de apagado<br>programada previamente.|shutdown -r now(Reinicia<br>el servidor inmediatamente).|
|poweroff|Envía la orden directa e<br>inmediata de apagado a la<br>máquina.|-f →Fuerza el apagado inmediato<br>sin contactar con el gestor de<br>init/systemd.|poweroff -f(Fuerza la<br>parada inmediata de la<br>máquina).|
|reboot|Reinicia de forma directa<br>el sistema operativo.|-f →Fuerza el reinicio inmediato sin<br>sincronizar adecuadamente los<br>demonios.|reboot(Reinicia el sistema<br>de forma segura).|
|uptime|Muestra cuánto tiempo<br>lleva encendido el<br>sistema, usuarios y carga<br>media de CPU.|-p →Muestra el tiempo encendido<br>en formato legible para humanos.<br>-s →Muestra la fecha y hora exacta<br>del arranque.|uptime -p(Devuelve<br>up 2<br>hours, 15 minutes).|
|alias|Crea atajos<br>personalizados o muestra<br>los alias registrados en la<br>sesión.|-p →Lista todos los alias definidos<br>en la sesión actual en formato<br>reutilizable.|alias ll='ls -la'(Crea el<br>atajo<br>llpara ejecutar<br>automáticamente<br>ls -la).|
|unalias|Elimina alias previamente<br>definidos en la sesión<br>actual de la terminal.|-a →Elimina la totalidad de los alias<br>registrados en la sesión activa.|unalias ll(Borra el alias<br>llcreado anteriormente).|

### Variables de entorno

| **Comando** | **Descripción general** | **Opciones / modificadores** | **Ejemplo y resultado** |
|---|---|---|---|
|echo|Muestra una línea de|-n →Suprime el salto de línea al|echo $PATH(Muestra la lista|
||texto o el contenido de<br>variables de entorno en<br>pantalla.|final del texto.<br>-e →Habilita la interpretación de<br>secuencias de escape con barra<br>invertida (<br>\n,<br>\t).|de directorios incluidos en la<br>variable<br>PATH).|
|export|Exporta variables para<br>que sean heredadas por|-n →Remueve la marca de<br>exportación de una variable.|export<br>PATH=$PATH:/usr/local/bi|
||subprocesos o procesos<br>hijo.|-p →Imprime la lista de todas las<br>variables exportadas.|n(Añade<br>/usr/local/bin<br>al final de la variable<br>PATH).|

---

## 2. Sistema de Ayuda e Historial 📚

### Consulta de ayuda e historial de comandos

| **Comando** | **Descripción general** | **Opciones / modificadores** | **Ejemplo y resultado** |
|---|---|---|---|
|man|Muestra la página de<br>manual detallada y<br>estructurada de un<br>comando o fichero.|Sección →Especifica la sección de<br>manual (ej. 1 comandos, 5 archivos de<br>configuración).<br>-k →Busca palabras clave en todas<br>las descripciones (equivalente a<br>apropos).|man 5 passwd(Abre la<br>ayuda sobre el formato y<br>estructura del fichero<br>/etc/passwd).|
|whatis|Muestra una breve<br>descripción de una sola<br>línea sobre un comando.|-w →Permite el uso de comodines<br>en el nombre.<br>-r →Permite buscar usando<br>expresiones regulares.|whatis ls(Muestra:<br>ls<br>(1) - list directory<br>contents).|
|apropos|Busca en las<br>descripciones de<br>manuales cualquier<br>comando que contenga<br>una palabra.|-e →Realiza una búsqueda de<br>coincidencia exacta.<br>-r →Utiliza patrones de expresiones<br>regulares.|apropos partition(Lista<br>todos los comandos cuyas<br>páginas de manual mencionan<br>"partition").|
|history|Muestra la lista<br>cronológica de los<br>comandos ejecutados<br>previamente en la<br>terminal.|-c →Limpia el historial completo de<br>comandos guardado en la memoria<br>actual.<br>-d N →Elimina la línea en la<br>posición N del historial.<br>-w →Guarda el historial actual en el<br>archivo<br>~/.bash_history.|history -c(Vacía la<br>memoria del historial de la<br>consola activa).|

---

## 3. Gestión de Ficheros, Directorios e Ínodos 📁

### Navegación, listado y gestión de archivos y directorios

| **Comando** | **Descripción general** | **Opciones / modificadores** | **Ejemplo y resultado** |
|---|---|---|---|
|cd|Cambia el directorio de<br>trabajo actual de la<br>terminal.|- →Regresa al directorio de trabajo<br>en el que se estaba anteriormente.<br>~ →Dirige directamente al directorio<br>personal del usuario<br>(<br>/home/usuario).|cd /var/log(Desplaza la<br>posición de trabajo actual al<br>directorio<br>/var/log).|
|ls|Muestra la lista de<br>archivos y subdirectorios<br>contenidos en un<br>directorio.|-l →Listado en formato largo<br>(permisos, propietarios, tamaño,<br>fecha).<br>-a →Muestra archivos ocultos (los<br>que inician con<br>.).<br>-R →Lista de forma recursiva<br>subdirectorios.<br>-d →Muestra la información del<br>directorio en sí, no de su contenido.<br>-i →Muestra el número de ínodo<br>asignado al archivo.|ls -la /home(Muestra<br>todos los archivos, incluidos<br>ocultos, en formato detallado).|
|mkdir|Crea uno o múltiples<br>directorios en el sistema<br>de archivos.|-p →Crea los directorios padres o<br>intermedios si no existen previamente.<br>-v →Muestra un mensaje<br>confirmando cada directorio creado.|mkdir -p<br>/mnt/disco1/datos(Crea la<br>estructura completa de<br>carpetas sin dar error si ya<br>existen).|
|rmdir|Elimina únicamente<br>directorios que se<br>encuentren<br>completamente vacíos.|-p →Elimina también los directorios<br>padres si quedan vacíos tras el<br>borrado.|rmdir -p<br>carpeta/subcarpeta(Borra<br>subcarpetay<br>carpetasi<br>ambas quedan vacías).|
|rm|Elimina permanentemente<br>archivos o estructuras de<br>directorios del disco.|-r/<br>-R →Elimina directorios y todo<br>su contenido de forma recursiva.<br>-f →Fuerza la eliminación<br>ignorando archivos inexistentes y sin<br>pedir confirmación.<br>-i →Solicita confirmación verbal<br>antes de borrar cada archivo.|rm -rf /tmp/pruebas<br>(Borra la carpeta<br>/tmp/pruebasy todo su<br>contenido sin pedir<br>confirmación).|
|cp|Copia archivos o<br>directorios de una ruta de<br>origen a una de destino.|-r/<br>-R →Copia directorios de<br>forma recursiva con todos sus<br>elementos.<br>-p →Mantiene los permisos, fechas<br>de modificación y propietarios<br>originales.<br>-v →Muestra el detalle de los<br>archivos que se van copiando.|cp -r /origen /destino<br>(Duplica la carpeta<br>/origeny<br>su contenido dentro de<br>/destino).|

### Movimiento, renombrado y enlaces

| **Comando** | **Descripción general** | **Opciones / modificadores** | **Ejemplo y resultado** |
|---|---|---|---|
|mv|Mueve archivos o<br>directorios de posición o<br>los renombra.|-i →Solicita confirmación antes de<br>sobreescribir un archivo en el destino.<br>-n →Evita sobreescribir cualquier<br>archivo existente en el destino.<br>-v →Explica de forma detallada las<br>acciones realizadas.|mv viejo.txt nuevo.txt<br>(Renombra el archivo<br>viejo.txtcomo<br>nuevo.txt).|
|touch|Crea un archivo vacío o<br>actualiza la marca de<br>tiempo de un archivo<br>existente.|-a →Modifica únicamente la hora de<br>último acceso.<br>-m →Modifica únicamente la hora de<br>última modificación.<br>-c →Evita crear el archivo si este no<br>existía en el disco.|touch /tmp/test.txt<br>(Crea el archivo vacío<br>test.txten el directorio<br>/tmp).|
|ln|Crea enlaces rígidos<br>(duros) o simbólicos<br>(blandos) entre archivos.|-s →Crea un enlace simbólico o<br>acceso directo (apunta a la ruta del<br>archivo original).<br>-f →Fuerza la creación del enlace<br>eliminando el destino si ya existía.|ln -s /var/log/syslog<br>~/log_link(Crea el enlace<br>simbólico<br>log_link<br>apuntando a<br>/var/log/syslog).|

---

## 4. Visualización, Edición y Filtros de Texto 📝

### Visualización y comparación de archivos

| **Comando** | **Descripción general** | **Opciones / modificadores** | **Ejemplo y resultado** |
|---|---|---|---|
|cat|Concatena y visualiza el<br>contenido entero de<br>archivos de texto en la<br>pantalla.|-n →Muestra el número de línea al<br>comienzo de cada una de ellas.<br>-b →Enumera solo las líneas que<br>contienen texto (omite vacías).<br>-s →Comprime múltiples líneas en<br>blanco consecutivas en una sola.|cat -n /etc/hosts<br>(Muestra las líneas del archivo<br>/etc/hostsnumeradas).|
|head|Muestra las primeras<br>líneas de un fichero (10<br>líneas por defecto).|-n N →Muestra las primeras N<br>líneas especificadas.<br>-c N →Muestra los primeros N<br>bytes de contenido del archivo.|head -n 5 /etc/passwd<br>(Muestra únicamente las<br>primeras 5 líneas de<br>/etc/passwd).|
|tail|Muestra las últimas líneas<br>de un fichero (10 líneas<br>por defecto).|-n N →Muestra las últimas N líneas<br>especificadas.<br>-f →Mantiene abierto el fichero<br>mostrando nuevas líneas en tiempo<br>real (seguimiento).|tail -f /var/log/syslog<br>(Monitorea en tiempo real las<br>últimas entradas del log).|
|diff|Compara dos archivos de<br>texto mostrando las líneas<br>donde difieren.|-y →Despliega la comparación lado<br>a lado en dos columnas paralelas.<br>-u →Despliega las diferencias en<br>formato unificado de parches.<br>-i →Ignora las diferencias entre<br>letras mayúsculas y minúsculas.|diff -y f1.txt f2.txt<br>(Muestra en paralelo las líneas<br>distintas entre ambos ficheros).|

### Conteo, edición y transformación de texto

| **Comando** | **Descripción general** | **Opciones / modificadores** | **Ejemplo y resultado** |
|---|---|---|---|
|wc|Cuenta el número de<br>líneas, palabras y<br>caracteres/bytes de un<br>archivo.|-l →Muestra únicamente el<br>recuento total de líneas.<br>-w →Muestra únicamente el<br>recuento total de palabras.<br>-c →Muestra únicamente el<br>recuento total de bytes.|wc -l /etc/passwd(Cuenta<br>el número total de<br>líneas/usuarios en<br>/etc/passwd).|
|nano|Editor de texto directo y<br>sencillo para la consola<br>Bash.|-m →Activa el soporte de puntero de<br>ratón dentro del editor.<br>-v →Abre el archivo en modo<br>exclusivo de solo lectura (visor).|nano /etc/fstab(Abre el<br>fichero<br>/etc/fstaben<br>pantalla para su edición).|
|vi / vim|Editor de texto avanzado<br>estructurado por modos<br>(comando, inserción,<br>línea).|-R →Abre el fichero en modo de solo<br>lectura.<br>+N →Posiciona el cursor<br>directamente en la línea número N al<br>abrir.|vi /etc/hosts(Abre el<br>editor vi para modificar el<br>fichero de hosts).|
|sort|Ordena las líneas de<br>archivos de texto o de<br>entradas de comandos.|-t SEP →Define el carácter<br>separador o delimitador de campos.<br>-k N →Especifica la posición del<br>campo por el cual se va a ordenar.<br>-n →Realiza una ordenación en<br>base al valor numérico.<br>-r →Invierte el sentido del<br>ordenamiento (descendente).|sort -t: -k3 -n<br>/etc/passwd(Ordena las<br>líneas de usuarios<br>numéricamente según su UID<br>en el campo 3).|
|tr|Transforma, sustituye o<br>elimina caracteres de la<br>entrada estándar<br>(incluidos saltos de línea y<br>retornos de carro).|-d →Elimina todos los caracteres<br>pertenecientes al conjunto indicado.<br>-s →Sustituye secuencias de<br>caracteres repetidos por una sola<br>instancia.<br>-c →Opera sobre el conjunto<br>inverso o complemento.<br>-d '\r' →Elimina los caracteres<br>de retorno de carro (<br>\r/ CR de<br>formato Windows/DOS) que alteran<br>o rompen la estructura de líneas en<br>Linux.|tr -s ' ' < archivo.txt<br>(Reemplaza secuencias de<br>múltiples espacios por un solo<br>espacio).<br>tr -d '\r' < win.txt ><br>linux.txt(Elimina los<br>saltos de retorno de carro<br>\rque afectan a la<br>estructura del archivo y<br>guarda el resultado limpio en<br>linux.txt).|
|sed|Editor de flujo para<br>realizar transformaciones<br>y sustituciones de texto en<br>la línea.|s/cad1/cad2/ →Sustituye la<br>primera aparición de cad1 por cad2 en<br>cada línea.<br>s/cad1/cad2/g →Sustitución global<br>de todas las apariciones en la línea.<br>-i →Guarda los cambios<br>directamente sobre el archivo original<br>(in-place).|sed 's/debian/ubuntu/g'<br>texto.txt(Reemplaza todas<br>las palabras "debian" por<br>"ubuntu").|

### Búsqueda y manipulación de datos por campos

| **Comando** | **Descripción general** | **Opciones / modificadores** | **Ejemplo y resultado** |
|---|---|---|---|
|grep|Filtra e imprime las líneas<br>que coinciden con un<br>patrón especificado.|-i →Ignora las diferencias entre<br>mayúsculas y minúsculas.<br>-v →Muestra las líneas que NO<br>coinciden con el patrón (filtro inverso).<br>-c →Imprime solo la cuenta total de<br>líneas coincidentes.<br>-r →Realiza la búsqueda de forma<br>recursiva dentro de directorios.<br>-w →Filtra buscando la palabra<br>exacta especificada.|grep -i "error"<br>/var/log/syslog(Busca<br>todas las líneas que contengan<br>"error" independientemente de<br>caja).|
|cut|Extrae campos, columnas<br>o secciones delimitadas<br>de cada línea.|-d SEP →Especifica el carácter<br>delimitador de campos (ej.<br>:o<br>espacio).<br>-f CAMPOS →Indica el número de<br>campo o rango a extraer (ej.<br>1,3o<br>2-5).|cut -d: -f1,7<br>/etc/passwd(Extrae el<br>nombre de usuario (campo 1) y<br>su shell (campo 7)).|
|paste|Une líneas de múltiples<br>archivos horizontalmente<br>separadas por un<br>delimitador.|-d SEP →Especifica el carácter<br>delimitador que separará los campos<br>unidos.<br>-s →Une las líneas de un mismo<br>archivo en una sola secuencia<br>horizontal.|paste -d: f1.txt f2.txt<br>(Une las líneas de<br>f1.txty<br>f2.txtutilizando<br>:como<br>separador).|
|awk|Lenguaje de<br>procesamiento para<br>analizar y filtrar datos<br>tabulares por campos.|-F SEP →Define el carácter<br>separador de campos de entrada.<br>'{print $N}' →Imprime el<br>contenido correspondiente al campo<br>N.<br>'$N=="val" {cmd}' →Ejecuta<br>comandos solo si el campo N coincide<br>con la condición.|awk -F: '$3>=1000 {print<br>$1}' /etc/passwd(Muestra<br>los usuarios cuyo UID (campo<br>3) es mayor o igual a 1000).|
|join|Une las líneas de dos<br>archivos basándose en<br>una columna o campo<br>común en clave.|-t SEP →Especifica el delimitador<br>de campos utilizado en los archivos.<br>-1 CAMPO →Especifica la columna<br>clave dentro del primer archivo.<br>-2 CAMPO →Especifica la columna<br>clave dentro del segundo archivo.|join -t: -1 1 -2 1<br>datos.txt email.txt(Une<br>ambos archivos combinando<br>las líneas que comparten la<br>misma clave en el campo 1).|

---

## 5. Búsqueda, Empaquetado y Compresión 🔍

### Búsqueda de archivos y compresión ZIP

| **Comando** | **Descripción general** | **Opciones / modificadores** | **Ejemplo y resultado** |
|---|---|---|---|
|find|Busca archivos dentro del<br>sistema jerárquico según<br>diversos criterios y ejecuta<br>acciones.|-name PATRÓN →Busca<br>coincidencias exactas por nombre de<br>archivo.<br>-iname PATRÓN →Busca por<br>nombre ignorando mayúsculas y<br>minúsculas.<br>-type T →Filtra por tipo de<br>elemento (<br>fpara archivos,<br>dpara<br>directorios).<br>-exec COM {} \; →Ejecuta un<br>comando sobre cada archivo<br>encontrado.|find / -iname "*joe*" -<br>exec cp {} /home/heidi<br>\;(Busca archivos que<br>contengan "joe" y los copia al<br>directorio<br>/home/heidi).|
|zip|Empaqueta y comprime<br>archivos o directorios en<br>formato comprimido<br>.zip.|-r →Comprime estructuras de<br>directorios de forma recursiva.<br>-q →Ejecuta la compresión en modo<br>silencioso sin salida por pantalla.<br>-v →Muestra el ratio de compresión<br>y detalles del proceso.|zip -r fotitos.zip<br>fotos/(Comprime toda la<br>carpeta<br>fotosy sus<br>subdirectorios en<br>fotitos.zip).|
|unzip|Extrae y desempaqueta el<br>contenido comprimido en<br>archivos de formato<br>.zip.|-d DESTINO →Define (o crea si<br>no existe) el directorio de destino<br>donde se extraerá el contenido. Si el<br>.zipcontiene archivos sueltos,<br>quedarán directamente bajo el<br>nombre de esa carpeta; si ya<br>incluye una carpeta interna, esta se<br>extraerá dentro de<br>DESTINO<br>conservando su nombre original.<br>-v →Muestra la lista detallada del<br>contenido sin proceder a extraer.<br>-l →Lista los ficheros comprimidos<br>mostrando su tamaño original.|unzip fotitos.zip -d<br>/tmp/fotos(Extrae el<br>contenido de<br>fotitos.zip<br>dentro de la carpeta<br>/tmp/fotos, creándola si no<br>existe).|

### Empaquetado TAR y compresión de archivos

| **Comando** | **Descripción general** | **Opciones / modificadores** | **Ejemplo y resultado** |
|---|---|---|---|
|tar|Empaqueta o<br>empaqueta/comprime<br>archivos en contenedores<br>.tar,<br>.tar.gzo<br>.tar.bz2.|-c →Crea un nuevo archivo<br>empaquetado.<br>-x →Extrae el contenido de un<br>archivo empaquetado.<br>-t →Visualiza el contenido del<br>contenedor sin extraerlo.<br>-v →Modo detallado (verbose)<br>mostrando archivos procesados.<br>-f ARCHIVO →Indica el nombre del<br>archivo de salida o entrada.<br>-z →Aplica compresión o<br>descompresión usando el algoritmo<br>Gzip.<br>-j →Aplica compresión o<br>descompresión usando el algoritmo<br>Bzip2.<br>-C DESTINO →Especifica el<br>directorio de destino para la<br>extracción.|tar -zcvf backup.tar.gz<br>/etc(Empaqueta y comprime<br>con gzip todo el directorio<br>/etcen<br>backup.tar.gz).|
|gzip|Comprime archivos de<br>texto o binarios<br>individuales<br>reemplazándolos por<br>extensión<br>.gz.|-d →Descomprime el archivo<br>.gz<br>restaurando el archivo original.<br>-r →Aplica la compresión de forma<br>recursiva sobre todos los archivos de<br>una carpeta.<br>-v →Muestra el porcentaje de<br>reducción de tamaño alcanzado.|gzip documento.txt<br>(Comprime<br>documento.txt<br>reemplazándolo por<br>documento.txt.gz).|
|gunzip|Descomprime archivos<br>que han sido previamente<br>comprimidos con gzip<br>(extensión<br>.gz).|-v →Muestra detalles e información<br>del archivo descomprimido.<br>-k →Mantiene el archivo<br>comprimido<br>.gzoriginal sin<br>eliminarlo.|gunzip documento.txt.gz<br>(Restaura el archivo<br>documento.txteliminando<br>el<br>.gz).|
|bzip2|Comprime archivos de<br>forma individual usando el<br>algoritmo Burrows-<br>Wheeler (<br>.bz2).|-d →Descomprime el archivo<br>.bz2<br>restaurando el original.<br>-v →Muestra el nivel de compresión<br>logrado durante el proceso.<br>-k →Mantiene el archivo original<br>intacto tras la compresión.|bzip2 archivo.txt<br>(Comprime<br>archivo.txt<br>produciendo<br>archivo.txt.bz2).|
|bunzip2|Descomprime ficheros<br>que fueron comprimidos<br>utilizando el formato bzip2<br>(<br>.bz2).|-v →Muestra información detallada<br>durante el proceso de descompresión.<br>-k →Mantiene la copia del fichero<br>.bz2comprimido en el disco.|bunzip2 archivo.txt.bz2<br>(Restaura<br>archivo.txt<br>eliminando el contenedor<br>.bz2).|

---

## 6. Permisos, Propietarios, Usuarios, Grupos y Seguridad (SSH) 🔐

### Identidad, permisos y propiedad de archivos

| **Comando** | **Descripción general** | **Opciones / modificadores** | **Ejemplo y resultado** |
|---|---|---|---|
|id|Imprime la información<br>sobre la identidad del<br>usuario activo o de una<br>cuenta dada.|-u →Muestra únicamente el<br>identificador numérico de usuario<br>(UID).<br>-g →Muestra únicamente el<br>identificador del grupo principal (GID).<br>-G →Muestra todos los<br>identificadores de grupo a los que está<br>adscrito.|id usuario(Muestra el UID,<br>GID y la lista de grupos<br>asociados a la cuenta<br>usuario).|
|groups|Lista los nombres de los<br>grupos de usuarios a los<br>que pertenece una cuenta<br>especificada.|--help →Muestra el menú de<br>ayuda rápida.<br>--version →Muestra la versión de<br>la herramienta.|groups tecnico01<br>(Muestra:<br>tecnico01 :<br>tecnico01 tecnicos).|
|chmod|Asigna o modifica los<br>permisos de acceso<br>(lectura, escritura,<br>ejecución) sobre archivos.|-R →Aplica los cambios de permisos<br>recursivamente a carpetas y<br>subcarpetas.<br>u/g/o/a →Modo simbólico<br>(Usuario, Grupo, Otros, Todos).<br>+/-/= →Añade, quita o establece<br>permisos específicos.<br>755/644 →Modo octal numérico.<br>o+t →Asigna el Sticky Bit sobre<br>directorios.<br>g+s →Asigna el bit SETGID sobre<br>directorios.|chmod -R 775<br>/mnt/disco1/datos(Otorga<br>rwx a propietario y grupo, y r-x<br>a otros recursivamente).|
|umask|Muestra o define la<br>máscara de creación de<br>permisos por defecto del<br>sistema.|-S →Despliega el valor de la<br>máscara activa en formato simbólico<br>legible.|umask 022(Fija la máscara<br>temporal de modo que los<br>nuevos archivos tengan<br>permiso 644).|
|chown|Modifica el usuario<br>propietario y/o el grupo<br>propietario de archivos y<br>directorios.|-R →Aplica la modificación de<br>propietario de forma recursiva.<br>--reference=F →Copia la<br>asignación de propietario tomada<br>desde otro fichero F.|chown -R root:tecnicos<br>/mnt/info(Cambia el<br>propietario a<br>rooty el grupo<br>a<br>tecnicosrecursivamente).|
|chgrp|Modifica de forma<br>exclusiva el grupo<br>propietario asignado a un<br>archivo o carpeta.|-R →Aplica el cambio de grupo<br>propietario de forma recursiva a todo<br>el contenido.|chgrp tecnicos<br>/mnt/disco1/informacion<br>(Asigna el grupo<br>tecnicosal<br>directorio especificado).|

### Cuentas, privilegios y acceso remoto SSH

| **Comando** | **Descripción general** | **Opciones / modificadores** | **Ejemplo y resultado** |
|---|---|---|---|
|adduser /<br>useradd|Crea una nueva cuenta de<br>usuario en el sistema o<br>añade un usuario a un<br>grupo existente.|usuario grupo →Añade una<br>cuenta de usuario existente a un<br>grupo de trabajo.<br>-m →Fuerza la creación del<br>directorio personal (home) del usuario.<br>-s SHELL →Asigna el intérprete de<br>comandos por defecto para el usuario.|sudo adduser tecnico01<br>tecnicos(Registra el usuario<br>tecnico01y lo incorpora al<br>grupo<br>tecnicos).|
|groupadd|Crea y registra un nuevo<br>grupo de trabajo de<br>usuarios en el sistema.|-g GID →Fuerza la asignación de<br>un identificador de grupo numérico<br>específico (GID).|sudo groupadd tecnicos<br>(Crea el grupo de usuarios de<br>nombre<br>tecnicosen el<br>sistema).|
|sudo|Ejecuta un comando con<br>los permisos y privilegios<br>del superusuario (root) o<br>de otro usuario.|-u USUARIO →Ejecuta la instrucción<br>bajo la identidad del usuario<br>especificado.<br>-i →Inicia una shell de login<br>interactiva con entorno de<br>superusuario.|sudo -u tecnico01 touch<br>prueba.txt(Crea el archivo<br>prueba.txtcomo si fuera el<br>usuario<br>tecnico01).|
|ssh-keygen|Genera un par de claves<br>criptográficas de<br>autenticación (pública y<br>privada) para SSH.|-t TIPO →Especifica el tipo de<br>algoritmo de cifrado (ej.<br>rsao<br>ed25519).<br>-b BITS →Establece la longitud en<br>bits de la clave generada (ej. 4096).<br>-f RUTA →Especifica el nombre de<br>archivo donde guardar las claves.|ssh-keygen -t ed25519<br>(Genera las claves<br>id_ed25519y<br>id_ed25519.puben<br>~/.ssh/).|
|ssh-copy-<br>id|Instala la clave pública del<br>usuario en el archivo<br>authorized_keysde un<br>host remoto.|-i ARCHIVO →Especifica la ruta a la<br>clave pública concreta que se va a<br>transferir.|ssh-copy-id -i<br>~/.ssh/id_rsa.pub<br>root@192.168.1.50(Copia<br>la clave pública al servidor<br>remoto para permitir login sin<br>clave).|
|ssh|Inicia una conexión de<br>consola interactiva y<br>segura mediante<br>protocolo SSH hacia un<br>host.|-p PUERTO →Especifica el puerto<br>TCP de conexión remota si es distinto<br>de 22.<br>-i CLAVE →Indica la ruta del<br>archivo de clave privada para<br>autenticarse.<br>comando →Ejecuta un comando en<br>el servidor remoto sin iniciar sesión<br>interactiva.|ssh usuario@192.168.1.50<br>uptime(Conecta al servidor<br>remoto, ejecuta<br>uptimey<br>cierra la sesión).|
|scp|Transfiere archivos y<br>directorios de forma<br>segura entre hosts<br>conectados por red vía<br>SSH.|-r →Copia estructuras de<br>directorios completas de forma<br>recursiva.<br>-P PUERTO →Especifica el puerto<br>de conexión SSH en el servidor<br>remoto.|scp -r /local/dir<br>usuario@192.168.1.50:/re<br>moto/(Copia la carpeta<br>/local/diral servidor<br>remoto especificado).|

### Transferencia interactiva por SFTP

| **Comando** | **Descripción general** | **Opciones / modificadores** | **Ejemplo y resultado** |
|---|---|---|---|
|sftp|Abre un cliente interactivo|-P PUERTO →Especifica el puerto|sftp|
||de transferencia segura<br>de archivos basado en el|de servicio en el servidor remoto.|usuario@192.168.1.50<br>(Inicia la sesión interactiva para|
||protocolo SSH.||enviar y recibir ficheros en<br>remoto).|

---

## 7. Diagnóstico del Sistema, Discos, Red y Servicios 🩺

### Información del sistema y registros

| **Comando** | **Descripción general** | **Opciones / modificadores** | **Ejemplo y resultado** |
|---|---|---|---|
|journalctl|Consulta y monitoriza las<br>entradas de log del<br>sistema gestionadas por<br>systemd-journald.|-f →Mantiene abierto el visor<br>mostrando nuevas entradas de log en<br>tiempo real.<br>-u SERVICIO →Filtra y muestra<br>únicamente los registros del servicio<br>indicado.<br>-b →Muestra únicamente los<br>registros generados desde el último<br>arranque.|journalctl -u<br>apache2.service -f<br>(Monitorea los mensajes de log<br>generados por el servicio<br>Apache2).|
|dmesg|Imprime el buffer de<br>mensajes emitidos por el<br>núcleo (kernel) durante el<br>arranque y ejecución.|-T →Formatea las marcas de tiempo<br>en un formato de fecha/hora<br>inteligible.<br>-l NIVEL →Filtra los mensajes de<br>registro por nivel de criticidad (ej.<br>err,<br>warn).|dmesg -T | grep -i<br>"eth"(Muestra eventos del<br>kernel relativos a tarjetas de<br>red con marcas de tiempo).|
|lsb_releas<br>e|Reporta la información de<br>versión y datos del<br>fabricante de la<br>distribución Linux activa.|-a →Imprime todos los campos de<br>información disponibles (ID, versión,<br>codename).|lsb_release -a(Despliega<br>detalles como<br>Distributor<br>ID: Debian, Release: 13).|
|gnome-<br>shell|Binario del entorno gráfico<br>GNOME utilizado para la<br>gestión del escritorio.|--version →Muestra el número de<br>versión del entorno gráfico instalado.|gnome-shell --version<br>(Imprime la versión exacta del<br>entorno de escritorio GNOME).|
|uname|Muestra datos sobre el<br>sistema operativo, la<br>arquitectura del<br>procesador y el kernel.|-a →Muestra toda la información<br>integrada (kernel, hostname,<br>arquitectura).<br>-r →Imprime únicamente la versión<br>de release del núcleo (kernel).<br>-m →Imprime la arquitectura de<br>hardware (ej.<br>x86_64o<br>aarch64).|uname -a(Imprime detalles<br>del kernel Linux, nombre del<br>host y arquitectura).|

### Memoria, discos y espacio de almacenamiento

| **Comando** | **Descripción general** | **Opciones / modificadores** | **Ejemplo y resultado** |
|---|---|---|---|
|free|Reporta la capacidad,<br>ocupación y disponibilidad<br>de la memoria RAM y la<br>memoria SWAP.|-m →Despliega todos los valores<br>numéricos de memoria expresados en<br>Megabytes.<br>-h →Muestra los valores de<br>memoria en unidades legibles (MB,<br>GB) automáticamente.<br>-s N →Refresca la información en<br>pantalla continuamente cada N<br>segundos.|free -h(Muestra el estado<br>de la RAM y Swap en GB/MB<br>de fácil lectura).|
|df|Muestra el reporte de<br>ocupación de espacio de<br>los sistemas de archivos<br>que están montados.|-h →Formatea los tamaños de disco<br>en unidades legibles por humanos<br>(MB, GB).<br>-T →Incluye una columna que<br>especifica el tipo de sistema de<br>archivos (ext4, ntfs).<br>-a →Incluye en la lista los sistemas<br>de archivos virtuales o ficticios.|df -hT(Muestra la<br>capacidad, uso y tipo de FS de<br>cada partición montada).|
|du|Calcula y estima el uso de<br>espacio en disco ocupado<br>por ficheros y directorios.|-h →Muestra los tamaños<br>calculados en un formato fácil de leer<br>(KB, MB, GB).<br>-s →Muestra únicamente el tamaño<br>total sumado del directorio<br>especificado.<br>-a →Muestra el cálculo de tamaño<br>para todos los archivos individuales.|du -hs /home(Imprime el<br>tamaño total acumulado<br>ocupado por el directorio<br>/home).|
|lsblk|Presenta la lista jerárquica<br>en forma de árbol de los<br>dispositivos de bloque<br>(discos).|-f →Muestra los sistemas de<br>archivos creados, etiquetas de<br>volumen y sus UUIDs.<br>-a →Muestra todos los dispositivos<br>de bloque incluidos los dispositivos<br>vacíos.|lsblk -f(Despliega la<br>estructura de discos,<br>particiones, puntos de montaje<br>y UUID).|
|fdisk|Manipulador interactivo de<br>tablas de particionado de<br>disco (MBR / GPT).|-l →Lista las tablas de particiones<br>de todos los discos conectados sin<br>entrar al menú.<br>disco →Abre el menú de comando<br>interactivo sobre el dispositivo dado.|sudo fdisk -l(Despliega la<br>estructura de particiones de<br>todos los discos del sistema).|
|blkid|Consulta los atributos de<br>los dispositivos de<br>almacenamiento<br>(sistemas de ficheros y<br>UUID).|-s UUID →Filtra para mostrar<br>únicamente la clave correspondiente<br>al identificador UUID.<br>-o value →Imprime solo el valor<br>bruto del parámetro sin la etiqueta de<br>campo.|blkid -s UUID -o value<br>/dev/sdb1(Devuelve el<br>código UUID de la partición<br>/dev/sdb1).|

### Sistemas de archivos, montaje y configuración del host

| **Comando** | **Descripción general** | **Opciones / modificadores** | **Ejemplo y resultado** |
|---|---|---|---|
|mkfs|Formatea una partición<br>asignándole un sistema<br>de archivos específico<br>(ext4, vfat, ntfs).|-f →Fuerza el formateo<br>sobreescribiendo cualquier sistema de<br>ficheros existente.<br>-F 32 →(Usado en<br>mkfs.vfat)<br>Asigna el formato específico FAT32.<br>-L ETIQUETA →Establece un<br>nombre o etiqueta de volumen para la<br>partición.|sudo mkfs.ext4 -f<br>/dev/sdb1(Formatea de<br>forma forzada la partición<br>/dev/sdb1en formato<br>EXT4).|
|fsck|Verifica y repara la<br>consistencia de sistemas<br>de archivos dañados en<br>unidades desmontadas.|-f →Fuerza la comprobación<br>minuciosa aunque el sistema figure<br>marcado como limpio.<br>-y →Repara de forma automática<br>cualquier inconsistencia hallada sin<br>consultar.|sudo fsck -fy /dev/sdb1<br>(Comprueba y repara<br>automáticamente la partición<br>/dev/sdb1).|
|mount|Conecta y monta una<br>partición dentro del árbol<br>de directorios del sistema<br>de archivos.|-t TIPO →Especifica el formato del<br>sistema de archivos (ext4, vfat, ntfs-<br>3g).<br>-o OPCIONES →Define parámetros<br>de montaje (<br>ro,<br>rw,<br>defaults,<br>user,<br>noauto).<br>-a →Monta la totalidad de los<br>sistemas definidos en<br>/etc/fstab<br>marcados con<br>auto.|sudo mount -t ext4<br>/dev/sdb1 /mnt/datos1<br>(Monta la partición<br>/dev/sdb1en la ruta<br>/mnt/datos1).|
|umount|Desconecta y desmonta<br>un sistema de archivos<br>activo liberando el<br>dispositivo.|-f →Fuerza el desmontaje directo<br>en caso de inaccesibilidad del recurso.<br>-l →Realiza un desmontaje diferido<br>(lazy) desacoplando la unidad al<br>liberar tareas.<br>-v →Explica de forma detallada el<br>proceso de desmontaje.|sudo umount /mnt/datos1<br>(Desmonta la partición<br>acoplada en<br>/mnt/datos1).|
|chroot|Ejecuta un comando o<br>shell cambiando la ruta<br>raíz (<br>/) del proceso a<br>otro directorio.|directorio →Define la nueva<br>carpeta que actuará como directorio<br>raíz del sistema.<br>comando →Ejecuta la instrucción<br>dentro de la nueva raíz de archivos.|sudo chroot /mnt(Cambia<br>la raíz del sistema a<br>/mnt<br>para labores de mantenimiento<br>y rescate).|
|hostname|Muestra o establece el<br>nombre de red que<br>identifica a la máquina.|-I →Muestra la totalidad de<br>direcciones IP asociadas a las tarjetas<br>del equipo.<br>-f →Despliega el nombre de<br>dominio totalmente cualificado<br>(FQDN).|hostname(Muestra el nombre<br>con el que el equipo se<br>identifica en la red).|

### Servicios y configuración de red

| **Comando** | **Descripción general** | **Opciones / modificadores** | **Ejemplo y resultado** |
|---|---|---|---|
|hostnamect<br>l|Controla y establece de<br>forma permanente el<br>nombre del equipo y sus<br>parámetros en systemd.|set-hostname NOMBRE →Asigna un<br>nuevo nombre de host de forma<br>permanente en el sistema.|sudo hostnamectl set-<br>hostname debian1(Modifica<br>de forma permanente el<br>nombre del equipo a<br>debian1).|
|systemctl|Controla el estado y la<br>ejecución de los servicios<br>y demonios en sistemas<br>con systemd.|status SERVICIO →Muestra el<br>estado operativo, errores y logs del<br>servicio.<br>start SERVICIO →Arranca de<br>inmediato el servicio especificado.<br>stop SERVICIO →Detiene de<br>inmediato la ejecución del servicio.<br>restart SERVICIO →Reinicia el<br>servicio detenido o en ejecución.<br>reload SERVICIO →Recarga la<br>configuración sin detener la ejecución<br>del servicio.|sudo systemctl restart<br>networking(Reinicia el<br>servicio de gestión de red en el<br>sistema).|
|netplan|Gestiona la configuración<br>de las tarjetas de red en<br>Ubuntu Server mediante<br>archivos YAML.|apply →Aplica los cambios de<br>configuración guardados en<br>/etc/netplan/.<br>try →Comprueba la configuración<br>de red permitiendo deshacer en caso<br>de error.|sudo netplan apply<br>(Aplica de inmediato la<br>configuración de red<br>establecida en Netplan).|
|ip|Herramienta de gestión<br>avanzada para interfaces<br>de red, direcciones IP y<br>tablas de ruta.|a/<br>address →Lista las tarjetas de<br>red con sus direcciones IP<br>configuradas.<br>link →Muestra el estado operativo<br>físico de los enlaces de las tarjetas de<br>red.<br>r/<br>route →Muestra la tabla de<br>enrutamiento y la puerta de enlace por<br>defecto.<br>a flush dev INT →Elimina todas<br>las direcciones IP asociadas a la<br>interfaz especificada.|ip a(Muestra todas las<br>tarjetas de red y las<br>direcciones IP asignadas).|
|ifup|Activa una interfaz de red<br>usando los valores<br>configurados en<br>/etc/network/interfa<br>ces.|-a →Activa la totalidad de las<br>tarjetas de red configuradas como<br>automáticas.|sudo ifup enp0s3(Levanta<br>y activa la tarjeta de red<br>enp0s3).|
|ifdown|Desactiva una tarjeta de<br>red usando la<br>configuración de<br>/etc/network/interfa<br>ces.|-a →Desactiva todas las tarjetas de<br>red actualmente en funcionamiento.|sudo ifdown enp0s3<br>(Desactiva y apaga la tarjeta<br>de red<br>enp0s3).|

### DNS y descarga de archivos

| **Comando** | **Descripción general** | **Opciones / modificadores** | **Ejemplo y resultado** |
|---|---|---|---|
|nslookup|Consulta los servidores<br>DNS para resolver<br>nombres de dominio a IP<br>o viceversa.|dominio →Solicita la dirección IP<br>asociada al nombre de dominio<br>consultado.|nslookup google.com<br>(Devuelve las direcciones IP<br>asociadas al dominio<br>google.com).|
|resolvectl|Muestra y gestiona el<br>estado de resolución de<br>nombres DNS en servicios<br>systemd-resolved.|dns →Muestra los servidores DNS<br>actualmente asignados por tarjeta de<br>red.<br>status →Despliega el estado<br>completo de resolución y dominios de<br>búsqueda.|resolvectl dns(Muestra la<br>lista de servidores DNS<br>asociados a cada interfaz).|
|wget|Descarga archivos desde<br>servidores web o FTP<br>mediante protocolos<br>HTTP, HTTPS y FTP de<br>forma no interactiva.|-O ARCHIVO →Guarda el archivo<br>descargadocon el nombre o ruta<br>especificados.<br>-c →Continúa una descarga<br>previamente interrumpida.<br>-q →Ejecuta la descarga en modo<br>silencioso sin mostrar salida por<br>pantalla.<br>-P DIRECTORIO →Guarda los<br>archivos descargados dentro del<br>directorio indicado.|wget -O plantilla.zip<br>https://ejemplo.com/arch<br>ivo.zip(Descarga el fichero<br>remoto y lo guarda localmente<br>como<br>plantilla.zip).|
|curl|Transfiere datos desde o<br>hacia un servidor<br>mediante protocolos como<br>HTTP, HTTPS o FTP<br>desde la línea de<br>comandos.|-O →Descarga el archivo remoto<br>conservando su nombre original.<br>-o ARCHIVO →Guarda la descarga<br>en el archivo local con el nombre<br>indicado.<br>-L →Sigue redirecciones HTTP<br>automáticamente si la URL ha<br>cambiado.<br>-s →Modo silencioso, oculta la barra<br>de progreso y mensajes de error.|curl -LO<br>https://ejemplo.com/inst<br>alador.deb(Descarga el<br>archivo siguiendo redirecciones<br>y manteniendo su nombre<br>original).|

---

## 8. Gestión de Paquetes y Repositorios 📦

### Administración de paquetes y repositorios APT

| **Comando** | **Descripción general** | **Opciones / modificadores** | **Ejemplo y resultado** |
|---|---|---|---|
|apt update /<br>apt-get update|Actualiza el índice local de paquetes<br>disponibles en los repositorios.|—|sudo apt update<br>(Actualiza la lista de paquetes disponibles).|
|apt upgrade /<br>apt-get upgrade|Actualiza los paquetes instalados<br>a sus últimas versiones sin eliminar<br>paquetes.|—|sudo apt upgrade<br>(Instala las actualizaciones disponibles).|
|apt full-upgrade /<br>apt-get full-upgrade|Actualiza el sistema y puede instalar<br>o eliminar paquetes si es necesario<br>para completar la actualización.|—|sudo apt full-upgrade<br>(Actualiza el sistema y resuelve los cambios de dependencias).|
|apt install PAQUETE /<br>apt-get install PAQUETE|Instala el paquete indicado junto con<br>sus dependencias.|—|sudo apt install curl<br>(Instala curl y sus dependencias).|
|apt remove PAQUETE /<br>apt-get remove PAQUETE|Desinstala el paquete indicado, pero<br>conserva sus archivos de configuración.|—|sudo apt remove curl<br>(Desinstala curl y conserva su configuración).|
|apt purge PAQUETE /<br>apt-get purge PAQUETE|Desinstala el paquete indicado y elimina<br>también sus archivos de configuración.|—|sudo apt purge curl<br>(Elimina curl y sus archivos de configuración).|
|apt autoremove /<br>apt-get autoremove|Elimina los paquetes instalados<br>automáticamente que ya no son necesarios.|—|sudo apt autoremove<br>(Elimina dependencias que ya no se utilizan).|
|apt search TÉRMINO /<br>apt-cache search TÉRMINO|Busca en los paquetes disponibles los<br>que coincidan con el término indicado.|—|apt search editor<br>(Muestra paquetes relacionados con editor).|
|apt show PAQUETE /<br>apt-cache show PAQUETE|Muestra información detallada del<br>paquete, su versión y sus dependencias.|—|apt show curl<br>(Muestra los detalles del paquete curl).|
|apt policy PAQUETE /<br>apt-cache policy PAQUETE|Muestra las versiones disponibles del<br>paquete y cuál es la candidata a instalar.|—|apt policy curl<br>(Muestra las versiones disponibles de curl).|
|apt list --installed|Lista los paquetes actualmente<br>instalados en el sistema.|—|apt list --installed<br>(Muestra los paquetes instalados).|
|apt clean /<br>apt-get clean|Elimina todos los paquetes .deb<br>descargados de la caché local.|—|sudo apt clean<br>(Vacía la caché de paquetes descargados).|
|apt autoclean /<br>apt-get autoclean|Elimina de la caché los paquetes .deb<br>descargados que ya no están disponibles<br>en los repositorios.|—|sudo apt autoclean<br>(Retira de la caché los paquetes obsoletos).|
|add-apt-<br>repository|Añade o elimina<br>repositorios externos<br>(como PPAs en Ubuntu)<br>en la configuración de<br>APT.|ppa:USUARIO/PPA →Añade un<br>repositorio PPA e importa<br>automáticamente su clave GPG.<br>-r/<br>--remove →Elimina el<br>repositorio especificado de las fuentes<br>de software.<br>-y →Acepta automáticamente la<br>confirmación sin pedir intervención del<br>usuario.|sudo add-apt-repository<br>ppa:peterlevi/ppa<br>(Registra el repositorio PPA<br>indicado para instalar sus<br>paquetes mediante<br>apt).|

---

<sub>Fin del manual · GNU/Linux</sub>
