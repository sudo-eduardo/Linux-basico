# Introducción a GNU/Linux: Guía Esencial de Sistemas Operativos

> **Módulo:** Implantación de Sistemas Operativos  
> **Ciclo Formatividad:** CFGS Administración de Sistemas Informáticos en Red (ASIR)  
> **Autor de los Apuntes:** Manuel Domínguez  

Este documento constituye una síntesis exhaustiva y estructurada de los apuntes introductorios sobre **GNU/Linux**. Su propósito es ofrecer una visión clara, rigurosa y visualmente limpia sobre la historia, la arquitectura, las características técnicas y el ecosistema de distribuciones, con un análisis detallado del proyecto **Debian**.

---

## 1. Contexto e Introducción

La selección de un sistema operativo es una de las decisiones más estratégicas en la gestión informática. Durante décadas, la alternativa predominante en el ámbito del usuario final fue Microsoft Windows, mientras que la instalación y administración de sistemas alternativos quedaba reservada casi exclusivamente a usuarios avanzados.

En la actualidad, esta brecha se ha reducido de forma drástica. La integración de instaladores gráficos modernos e intuitivos en las principales distribuciones ha simplificado notablemente el proceso de despliegue, convirtiendo a Linux en una opción accesible tanto para usuarios personales como para entornos profesionales e industriales.

---

## 2. Historia y Orígenes: De UNIX a GNU/Linux

Para comprender la naturaleza de Linux, es fundamental analizar la evolución histórica de los sistemas multitarea y multiusuario desarrollados desde la segunda mitad del siglo XX.

### 2.1 La Era de UNIX y la Alternativa Educativa MINIX
A principios de los años 70 (con antecedentes en 1969 en los Laboratorios Bell de AT&T), Ken Thompson y Dennis Ritchie crearon la primera versión de **UNIX**. El sistema fue concebido bajo tres pilares fundamentales: ser multitarea, multiusuario y poseer un sistema de archivos altamente fiable.

En 1982 se lanzó la primera versión comercial de UNIX, cerrando su código fuente bajo licencias propietarias. Para superar esta limitación en el ámbito académico, el profesor Andrew Tanenbaum desarrolló **MINIX**, una variante educativa basada en UNIX pero sin restricciones de código ni licencias comerciales.

### 2.2 Linus Torvalds, Richard Stallman y la Licencia GPL
En 1991, el estudiante finés Linus Torvalds creó desde cero el núcleo **LINUX**. Aunque se inspiró directamente en la arquitectura y filosofía de UNIX, no utilizó ninguna línea de código propietario, dando origen a un clon libre conocido popularmente como sistema *Unix-like*.

En 1992, Linus incorporó su núcleo al **Proyecto GNU**, impulsado por Richard Stallman. El proyecto GNU aportaba un conjunto maduro de utilidades, compiladores y aplicaciones, pero carecía de un núcleo funcional. La integración de ambos componentes dio nacimiento al sistema operativo **GNU/Linux** bajo la Licencia Pública General (GPL).

| Sistema Operativo | Año de Origen | Creador(es) Principal(es) | Naturaleza del Código | Variantes / Certificados |
| :--- | :--- | :--- | :--- | :--- |
| **UNIX** | 1969 / 1970 | Ken Thompson, Dennis Ritchie | Propietario / Cerrado (desde 1982) | AIX (IBM), HP-UX, Solaris, BSD |
| **MINIX** | Década de 1980 | Andrew Tanenbaum | Educativo / Abierto | Variante pedagógica de UNIX |
| **GNU/Linux** | 1991 (Kernel) / 1992 (GNU) | Linus Torvalds, Richard Stallman | Libre (Licencia GPL) | Ubuntu, Debian, Fedora, Red Hat, Arch |

---

## 3. Arquitectura y Características Técnicas

GNU/Linux se distingue por una arquitectura modular que garantiza estabilidad, seguridad y compatibilidad multiplataforma.

### 3.1 Propiedades Fundamentales
* **Multiusuario y Multitarea**: Gestión simultánea de múltiples usuarios y ejecución de diversos procesos concurrentes de forma aislada e independiente.
* **Bibliotecas Compartidas**: Los archivos ejecutables comparten librerías comunes en memoria RAM, optimizando el consumo de recursos y el espacio en almacenamiento.
* **Soporte Multiplataforma**: Compatible con múltiples arquitecturas de hardware, tales como `amd64`, `arm64`, `i386`, `ia64` y `powerpc`.
* **Sistemas de Archivos Flexibles**: Soporte nativo para una amplia variedad de formatos de almacenamiento, entre los que destacan `ext4` y `ntfs`.
* **Consolas Virtuales**: Posibilidad de iniciar múltiples sesiones de trabajo independientes de forma simultánea desde una misma estación física.
* **Servidores Gráficos Avanzados**: Utilización de *X Window System* (X11) y del servidor gráfico de nueva generación *Wayland*, reconocido por su mayor eficiencia y modernidad.

### 3.2 La Estructura Gráfica: Un "Pastel por Capas"
La interfaz gráfica de Linux se organiza mediante un esquema jerárquico de abstracción que conecta las aplicaciones con el hardware del equipo:

1. **Aplicaciones del Usuario**: Programas finales de interfaz visual (Firefox, LibreOffice) o de terminal (`bash`, `zsh`).
2. **Shell Gráfica**: Capa de interacción directa del usuario (GNOME Shell, Plasma Shell).
3. **Entorno de Escritorio**: Conjunto integrado de elementos visuales, menús, ventanas y paneles (GNOME, KDE Plasma, XFCE, Cinnamon).
4. **Servidor Gráfico**: Intermediario gráfico que gestiona las ventanas y los dispositivos de entrada/salida (Wayland o X11).
5. **Shell de Línea de Comandos**: Intérprete que lee y procesa las órdenes del usuario (`bash`, `zsh`).
6. **Kernel de Linux**: Núcleo central que gestiona directamente los recursos físicos.
7. **Hardware**: Componentes físicos del equipo (CPU, Memoria RAM, Dispositivos).

| Capa Gráfica | Ejemplos Representativos | Función en el Sistema |
| :--- | :--- | :--- |
| **Kernel** | Linux | Administra directamente el hardware del sistema (procesador, memoria, buses). |
| **Servidor Gráfico** | X11 (Xorg) / Wayland | Se comunica con el kernel para renderizar ventanas y capturar eventos de ratón y teclado. |
| **Entorno de Escritorio** | GNOME, KDE Plasma, XFCE, Cinnamon | Proporciona la experiencia de usuario completa mediante paneles, gestores de archivos e iconos. |

---

## 4. El Ecosistema de Distribuciones

Una **Distribución de GNU/Linux** es un paquete integral de software compuesto por el núcleo (kernel), la shell y un conjunto seleccionado de aplicaciones orientadas a satisfacer las necesidades de un grupo de usuarios o entorno de trabajo específico.

> **Ecuación Fundamental de una Distribución:**
> $$\text{Distribución} = \text{Núcleo (Kernel)} + \text{Shell} + \text{Paquetes de Software}$$

Las distribuciones pueden estar conformadas exclusivamente por software libre o incorporar elementos privativos (como controladores de hardware) para maximizar la compatibilidad. Entre las más destacadas se encuentran:

* **Debian**: Distribución madre, libre y comunitaria, célebre por su absoluta estabilidad.
* **Ubuntu**: Basada en Debian, optimizada para facilitar la usabilidad en escritorio y servidor.
* **Fedora / Red Hat (RHEL)**: Orientadas al sector corporativo y la innovación tecnológica.
* **Arch Linux**: Sistema de construcción modular para usuarios que demandan control total.
* **Kali Linux**: Distribución especializada en ciberseguridad y hacking ético.
* **Linux Mint**: Centrada en brindar una experiencia de escritorio intuitiva y elegante.

---

## 5. Análisis en Profundidad: El Proyecto Debian

El **Proyecto Debian** es una comunidad internacional y descentralizada de desarrolladores y usuarios voluntarios que colaboran para crear un sistema operativo 100% libre denominado **Debian GNU/Linux**.

A diferencia de otras alternativas comerciales, Debian no persigue ánimo de lucro ni depende de una corporación privada. Cuenta con el soporte de organizaciones patrocinadoras que facilitan infraestructura y ofrece un repositorio que supera los **59.000 paquetes de software precompilado** bajo licencias libres.

### 5.1 Ramas de Desarrollo
Debian mantiene de forma simultánea al menos tres ramas de desarrollo para equilibrar innovación y estabilidad:

* 🟢 **Estable (Stable)**: La versión oficial recomendada para la mayoría de usuarios y entornos de producción. Garantiza una estabilidad máxima al incluir paquetes exhaustivamente probados.
* 🟡 **En Pruebas (Testing)**: Contiene paquetes candidatos a integrar la siguiente versión estable. Ofrece software más moderno con un riesgo controlado de inconsistencias.
* 🔴 **Inestable (Unstable / "Sid")**: Rama de desarrollo activo donde se incorporan las últimas novedades. Diseñada para desarrolladores y usuarios avanzados.

El ciclo de publicación sigue una progresión rigurosa de control de calidad:
$$\text{Desarrollo e Integración} \longrightarrow \text{Inestable (Sid)} \stackrel{\text{Pruebas de calidad}}{\longrightarrow} \text{En Pruebas (Testing)} \stackrel{\text{Congelación y validación}}{\longrightarrow} \text{Estable (Stable)}$$

### 5.2 Nomenclatura Basada en *Toy Story*
En homenaje a la película de animación de 1995, todas las versiones de Debian adoptan el nombre de un personaje de *Toy Story*:

| Versión | Nombre de Código | Personaje de Toy Story | Lanzamiento Oficial |
| :--- | :--- | :--- | :--- |
| **Debian 1.2** | Rex | Dinosaurio verde de plástico | Diciembre 1996 |
| **Debian 1.3** | Bo | Bo Peep, la pastora | Junio 1997 |
| **Debian 2.0** | Hamm | Cerdito hucha | Julio 1998 |
| **Debian 2.1** | Slink | Perrito muelle Slinky | Marzo 1999 |
| **Debian 2.2** | Potato | Señor Cara de Papa | Agosto 2000 |
| **Debian 3.0** | Woody | Protagonista de la saga | Julio 2002 |
| **Debian 3.1** | Sarge | Sargento de los soldados de plástico | Junio 2005 |
| **Debian 4.0** | Etch | Pizarra mágica de dibujo | Abril 2007 |
| **Debian 5.0** | Lenny | Binoculares de cuerda | Febrero 2009 |
| **Debian 6.0** | Squeeze | Alienígenas verdes de tres ojos | Febrero 2011 |
| **Debian 7.0** | Wheezy | Pingüino de goma con pajarita | Mayo 2013 |
| **Debian 8.0** | Jessie | Muñeca vaquera | Abril 2015 |
| **Debian 9.0** | Stretch | Pulpo morado elástico | Junio 2017 |
| **Debian 10.0** | Buster | Perro real de Andy | Julio 2019 |
| **Debian 11.0** | Bullseye | Caballo de madera de Woody | Agosto 2021 |
| **Debian 12.0** | Bookworm | Gusanito verde lector (*Toy Story 3*) | Junio 2023 |
| **Debian 13.0** | Trixie | Triceratops azul (*Toy Story 3*) | Agosto 2025 |

---

## 6. Caso de Éxito: Debian en la Estación Espacial Internacional (ISS)

En el año 2013, la **NASA** anunció la migración oficial de todos los ordenadores portátiles pertenecientes a los tripulantes de la Estación Espacial Internacional (ISS), reemplazando Microsoft Windows XP por **Debian GNU/Linux**.

La decisión técnica se justificó en la necesidad imperiosa de disponer de un sistema seguro, altamente estable y con control total del código fuente, subrayando que en una estación espacial en órbita, sufrir un fallo crítico o reiniciar un equipo no es una tarea sencilla. Este hecho ratifica la reputación de Debian como uno de los sistemas operativos más robustos de la industria.
