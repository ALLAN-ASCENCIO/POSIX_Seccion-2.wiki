## Tabla de Contenidos

1. [[El sistema de visualización: X11](https://github.com/ALLAN-ASCENCIO/POSIX_Seccion-2/wiki/_new#1-el-sistema-de-visualizaci%C3%B3n-x11)](#1-el-sistema-de-visualización-x11)
   - [[Arquitectura cliente-servidor](https://github.com/ALLAN-ASCENCIO/POSIX_Seccion-2/wiki/_new#11-arquitectura-cliente-servidor)](#11-arquitectura-cliente-servidor)
   - [[Componentes principales](https://github.com/ALLAN-ASCENCIO/POSIX_Seccion-2/wiki/_new#12-componentes-principales)](#12-componentes-principales)
   - [[Limitaciones y el camino hacia Wayland](https://github.com/ALLAN-ASCENCIO/POSIX_Seccion-2/wiki/_new#13-limitaciones-y-el-camino-hacia-wayland)](#13-limitaciones-y-el-camino-hacia-wayland)
2. [[GNOME](https://github.com/ALLAN-ASCENCIO/POSIX_Seccion-2/wiki/_new#2-gnome)](#2-gnome)
   - [[Historia y filosofía](https://github.com/ALLAN-ASCENCIO/POSIX_Seccion-2/wiki/_new#21-historia-y-filosof%C3%ADa)](#21-historia-y-filosofía)
   - [[Arquitectura técnica](https://github.com/ALLAN-ASCENCIO/POSIX_Seccion-2/wiki/_new#22-arquitectura-t%C3%A9cnica)](#22-arquitectura-técnica)
   - [[Versiones recientes](https://github.com/ALLAN-ASCENCIO/POSIX_Seccion-2/wiki/_new#23-versiones-recientes)](#23-versiones-recientes)
3. [[KDE Plasma](https://github.com/ALLAN-ASCENCIO/POSIX_Seccion-2/wiki/_new#3-kde-plasma)](#3-kde-plasma)
   - [[Historia y filosofía](https://github.com/ALLAN-ASCENCIO/POSIX_Seccion-2/wiki/_new#31-historia-y-filosof%C3%ADa)](#31-historia-y-filosofía)
   - [[Arquitectura técnica](https://github.com/ALLAN-ASCENCIO/POSIX_Seccion-2/wiki/_new#32-arquitectura-t%C3%A9cnica)](#32-arquitectura-técnica)
   - [[KDE Plasma 6 y la transición a Wayland](https://github.com/ALLAN-ASCENCIO/POSIX_Seccion-2/wiki/_new#33-kde-plasma-6-y-la-transici%C3%B3n-a-wayland)](#33-kde-plasma-6-y-la-transición-a-wayland)
4. [[Xfce](https://github.com/ALLAN-ASCENCIO/POSIX_Seccion-2/wiki/_new#4-xfce)](#4-xfce)
   - [[Historia y filosofía](https://github.com/ALLAN-ASCENCIO/POSIX_Seccion-2/wiki/_new#41-historia-y-filosof%C3%ADa)](#41-historia-y-filosofía)
   - [[Arquitectura técnica](https://github.com/ALLAN-ASCENCIO/POSIX_Seccion-2/wiki/_new#42-arquitectura-t%C3%A9cnica)](#42-arquitectura-técnica)
   - [[Xfce 4.20 y el avance hacia Wayland](https://github.com/ALLAN-ASCENCIO/POSIX_Seccion-2/wiki/_new#43-xfce-420-y-el-avance-hacia-wayland)](#43-xfce-420-y-el-avance-hacia-wayland)
5. [[Comparativa general](https://github.com/ALLAN-ASCENCIO/POSIX_Seccion-2/wiki/_new#5-comparativa-general)](#5-comparativa-general)
6. [[Referencias](https://github.com/ALLAN-ASCENCIO/POSIX_Seccion-2/wiki/_new#7-referencias)](#6-referencias)

---

## 1. El sistema de visualización: X11

### 1.1 Arquitectura cliente-servidor

El **X Window System** (conocido como X11 o simplemente X) es el sistema de ventanas estándar para sistemas operativos tipo Unix, incluyendo las distribuciones Linux. Su origen se remonta a 1984, cuando fue desarrollado como parte del **Proyecto Athena** en el Instituto Tecnológico de Massachusetts (MIT). El protocolo X se encuentra en su versión 11 desde septiembre de 1987, de ahí la denominación "X11".

La implementación de referencia actualmente es el **X.Org Server**, proyecto de software libre mantenido bajo la licencia MIT por la X.Org Foundation.

Su diseño fundamental se basa en un modelo **cliente-servidor transparente a la red**:

- El **X Server** gestiona la pantalla, el teclado y el ratón. Recibe eventos de los dispositivos de entrada y los distribuye a los clientes correspondientes.
- El **X Client** es cada aplicación gráfica. Se comunica con el servidor mediante el protocolo X11 para solicitar que se dibuje contenido en pantalla.
- **Xlib** es la biblioteca del lado del cliente que usan los toolkits gráficos (como GTK o Qt) para presentar interfaces de usuario enriquecidas.

Esta separación permite que cliente y servidor funcionen tanto en la misma máquina (comunicándose por *UNIX sockets* para mayor eficiencia) como en equipos distintos conectados en red, lo que habilita el reenvío gráfico remoto mediante `ssh -X`.

### 1.2 Componentes principales

En una pila gráfica completa sobre X11, intervienen los siguientes elementos:

- **Display Manager** (p.ej. GDM, SDDM): arranca el servidor X y gestiona el inicio de sesión gráfico.
- **Window Manager**: controla la posición, decoración y comportamiento de las ventanas. Puede ser externo (como i3 u Openbox) o integrado en el entorno de escritorio.
- **Compositor**: proporciona un búfer fuera de pantalla para cada cliente X (denominado *Compositor Overlay Window*, COW), que permite efectos visuales como transparencias, sombras y sincronización vertical.
- **Toolkit gráfico**: GTK (usado por GNOME y Xfce) o Qt (usado por KDE Plasma), que construyen los elementos de interfaz a partir de las primitivas de X11.

### 1.3 Limitaciones y el camino hacia Wayland

A pesar de su robustez y ubicuidad, X11 arrastra problemas de diseño de décadas:

- **Seguridad**: bajo X11, cualquier aplicación puede, en principio, capturar pulsaciones de teclado o contenido de pantalla de otras aplicaciones en ejecución. Esta ausencia de aislamiento representa un riesgo en entornos multiusuario o con software de terceros.
- **Latencia de red**: la arquitectura de doble viaje (*round-trip*) entre cliente y servidor introduce retardos perceptibles en determinadas operaciones.
- **Rendimiento de composición**: el modelo de renderizado del lado del servidor genera ineficiencias con el hardware de aceleración gráfica moderno.

Ante estos problemas, **Wayland** —presentado en 2008— se ha convertido en el sucesor natural de X11. En Wayland, el compositor actúa directamente como servidor de visualización, eliminando capas intermedias y adoptando un modelo de renderizado en el lado del cliente. Para 2025, las principales distribuciones (Ubuntu, Fedora, Red Hat Enterprise Linux) adoptaron Wayland como sesión predeterminada. X11 sigue disponible, pero entra en un proceso gradual de obsolescencia.

---

## 2. GNOME

### 2.1 Historia y filosofía

**GNOME** (acrónimo original de *GNU Network Object Model Environment*) es un entorno de escritorio libre y de código abierto destinado a sistemas Linux y Unix. Distribuido como escritorio predeterminado en distribuciones de amplio uso —Debian, Fedora, Ubuntu, Red Hat Enterprise Linux y SUSE Linux Enterprise—, es uno de los entornos más extendidos del mundo Linux.

El proyecto es desarrollado por la GNOME Foundation, con el apoyo de voluntarios y contribuidores corporativos, siendo Red Hat el mayor patrocinador institucional. En 2023 y 2024, el proyecto recibió un millón de euros del Fondo de Tecnología Soberana del gobierno alemán.

Su filosofía central es la **productividad sin distracciones**: una interfaz limpia, coherente y accesible, con énfasis en el cumplimiento de las Directrices de Interfaz Humana (HIG) en todas sus aplicaciones.

### 2.2 Arquitectura técnica

La pila técnica de GNOME se estructura en torno a los siguientes componentes:

- **GNOME Shell**: la interfaz de usuario principal, basada en JavaScript sobre el framework Clutter/Mutter.
- **Mutter**: el compositor y gestor de ventanas. Actúa como compositor Wayland nativo y como gestor de ventanas X11, siendo el núcleo del sistema de renderizado gráfico de GNOME.
- **GTK (GNOME Toolkit)**: el toolkit gráfico sobre el que se construyen todas las aplicaciones del entorno.
- **Libadwaita**: biblioteca de componentes de interfaz adaptativa que garantiza coherencia visual y compatibilidad con móviles y pantallas de alta densidad (HiDPI).
- **GVfs**: sistema de archivos virtual que abstrae el acceso a recursos remotos y dispositivos.
- **AT-SPI / ATK**: capa de accesibilidad que permite el uso de lectores de pantalla como Orca y métodos de entrada alternativos.

GNOME adopta Wayland como protocolo de visualización desde versiones tempranas de la rama 3.x, siendo actualmente la sesión recomendada y predeterminada.

### 2.3 Versiones recientes

| Versión | Nombre | Fecha de lanzamiento | Novedades destacadas |
|---------|--------|----------------------|----------------------|
| GNOME 47 | Denver | 18 sep. 2024 | Colores de acento personalizables en aplicaciones Libadwaita |
| GNOME 48 | Bengaluru | 19 mar. 2025 | Sistema de mosaico de ventanas, mejoras en Loupe y gestión de espacios de trabajo |
| GNOME 49 | Brescia | 17 sep. 2025 | Incluido en Fedora 43 y Ubuntu 25.10 |

La versión **GNOME 50** (prevista para principios de 2026) introduce una refactorización completa del pipeline de renderizado en Mutter, aprovechando más intensamente la aceleración GPU y declarando el soporte Wayland como *feature-complete* para la mayoría de los casos de uso.

En cuanto a consumo de recursos, pruebas comparativas en hardware idéntico sitúan a GNOME en torno a **1,2 GB de RAM** en reposo, haciéndolo el entorno más demandante de los analizados en este documento, a cambio de ofrecer la experiencia más pulida e integrada.

---

## 3. KDE Plasma

### 3.1 Historia y filosofía

**KDE** (originalmente *K Desktop Environment*) fue fundado en 1996 por Matthias Ettrich, estudiante de la Universidad de Tubinga, motivado por la falta de coherencia visual y de usabilidad en las aplicaciones Unix de la época. Hoy, KDE es una comunidad internacional de software libre representada legalmente por **KDE e.V.**, con sede en Alemania.

El proyecto se divide en tres subproyectos independientes:
- **KDE Plasma**: el entorno gráfico de escritorio.
- **KDE Frameworks**: colección de bibliotecas sobre Qt.
- **KDE Gear**: conjunto de aplicaciones (Kate, Kdenlive, Krita, digiKam, etc.).

La filosofía de KDE Plasma se resume en una máxima: **el usuario es el rey**. A diferencia de GNOME, que apuesta por la simplicidad y la restricción de opciones, Plasma ofrece una capacidad de personalización casi ilimitada, con más de 500 configuraciones individuales accesibles desde el panel de control.

### 3.2 Arquitectura técnica

Los componentes técnicos fundamentales de KDE Plasma son:

- **KWin**: el compositor y gestor de ventanas. Actúa como compositor Wayland nativo (`kwin`) y, de forma separada, como gestor X11 (`kwin_x11`). A partir de Plasma 6.4, `kwin_x11` ya no se instala por defecto.
- **Qt / QML**: el framework sobre el que se construye toda la interfaz. Desde Plasma 5, la interfaz gráfica migró completamente a QML, usando OpenGL para aceleración hardware.
- **KDE Frameworks**: más de 80 bibliotecas modulares que proveen funcionalidades reutilizables (integración con D-Bus, sistema de archivos, servicios de red, etc.).
- **KRunner**: lanzador universal que permite ejecutar aplicaciones, buscar archivos, realizar conversiones de unidades y monedas, y ejecutar cálculos, entre otras funciones.
- **Plasma Widgets (Plasmoids)**: elementos de interfaz escalables y reposicionables que pueden añadirse al escritorio o a los paneles, descargables desde la KDE Store.
- **KDE Connect**: herramienta que permite la integración con dispositivos móviles Android e iOS, compartiendo portapapeles, notificaciones y control multimedia.

### 3.3 KDE Plasma 6 y la transición a Wayland

**KDE Plasma 6**, lanzado el 28 de febrero de 2024, representa la actualización generacional más significativa del proyecto. Construido sobre Qt 6 y KDE Frameworks 6, sus cambios más relevantes son:

- Wayland se convierte en la **sesión predeterminada**, con X11 en posición secundaria.
- Soporte para **HDR** (*High Dynamic Range*) y corrección de daltonismo en sesión Wayland.
- Rediseño de la arquitectura de KWin, separando los módulos Wayland y X11 en bases de código distintas.
- X11 se declara formalmente **en proceso de obsolescencia** (*deprecated*), con fecha de eliminación prevista para 2027 en Plasma 7.

La versión **Plasma 6.5** (octubre 2025) incorpora esquinas inferiores redondeadas en ventanas con decoración Breeze, indicadores de nivel de tinta en impresoras compatibles, modo escala de grises y mejoras sustanciales en el tono de mapeo HDR.

En términos de consumo de memoria, KDE Plasma se sitúa en aproximadamente **400–600 MB** en reposo, una cifra notablemente inferior a la de GNOME manteniendo una riqueza funcional comparable.

---

## 4. Xfce

### 4.1 Historia y filosofía

**Xfce** (pronunciado como cuatro letras individuales: /ɛks ɛf siː iː/) es un entorno de escritorio libre para sistemas operativos tipo Unix. Su nombre tiene origen histórico en *XForms Common Environment*, aunque el proyecto fue reescrito por completo en dos ocasiones y ya no utiliza las herramientas XForms. El nombre se mantiene como identidad, sin constituir un acrónimo oficial.

Xfce fue creado por Olivier Fourdan y su desarrollo sigue la filosofía clásica de Unix: **modularidad, reutilización y adherencia a estándares**, en particular a los definidos en freedesktop.org.

Su objetivo declarado es ser **rápido y de bajo consumo de recursos** sin renunciar a una apariencia visual atractiva ni a la facilidad de uso. Por estas razones, es el entorno preferido para hardware antiguo o con recursos limitados, así como para usuarios que valoran la estabilidad y la velocidad sobre la riqueza visual.

### 4.2 Arquitectura técnica

Xfce es altamente modular: sus componentes se distribuyen en múltiples paquetes independientes. Los principales son:

- **Xfwm4**: el gestor de ventanas de Xfce. Integra su propio gestor de composición desde la versión 4.2, aunque sin efectos visuales intensivos. El desarrollo de una versión Wayland nativa (Xfwl4) está en curso para la versión 4.22.
- **Xfdesktop**: el gestor del escritorio, responsable del fondo de pantalla y los iconos del escritorio.
- **Xfce4-panel**: el panel de la barra de tareas, altamente configurable.
- **Thunar**: el gestor de archivos predeterminado. Destaca por su velocidad, bajo consumo de memoria y soporte de plugins. Desde Xfce 4.20 soporta URLs remotas IPv6, creación de enlaces simbólicos en ubicaciones remotas y decoraciones en el lado del cliente (CSD).
- **GTK**: Xfce utiliza el toolkit GTK (actualmente GTK 3), compartido con GNOME.
- **Xfce4-settings**: el gestor centralizado de configuración del escritorio.
- **libxfce4windowing**: nueva biblioteca de abstracción de ventanas introducida en Xfce 4.20 para independizar el código de las aplicaciones del sistema de ventanas subyacente (X11 o Wayland).

El consumo de RAM en reposo de Xfce se sitúa en torno a **250 MB**, siendo uno de los entornos más eficientes entre los que ofrecen una experiencia de escritorio completa.

### 4.3 Xfce 4.20 y el avance hacia Wayland

**Xfce 4.20**, lanzado el 15 de diciembre de 2024, es el resultado de casi dos años de desarrollo desde la versión anterior (4.18). Sus características más relevantes son:

- **Soporte experimental de Wayland**: casi todos los componentes de Xfce son ahora compatibles con Wayland mediante compositors externos como **Labwc** o **Wayfire**, dado que el propio Xfwm aún no cuenta con soporte Wayland completo.
- **Mejoras en HiDPI**: mejor soporte para pantallas de alta densidad de píxeles.
- **libxfce4windowing**: biblioteca de abstracción que aísla el código de las aplicaciones del sistema de ventanas, facilitando la transición futura.
- La sesión Wayland de Xfce 4.20 se considera **experimental** y está recomendada únicamente para usuarios avanzados.

El desarrollo del compositor Wayland nativo de Xfce, denominado **Xfwl4**, fue anunciado en enero de 2026, con hoja de ruta publicada en el blog oficial del proyecto.

La filosofía del proyecto respecto a la transición es característica: **gradual y deliberada**, priorizando la robustez sobre la velocidad de adopción.

---

## 5. Comparativa general

La siguiente tabla resume las características más relevantes de cada entorno en el estado actual (2025–2026):

| Característica | GNOME 48–49 | KDE Plasma 6.x | Xfce 4.20 |
|---|---|---|---|
| **Toolkit gráfico** | GTK 4 + Libadwaita | Qt 6 + KDE Frameworks 6 | GTK 3 |
| **Gestor de ventanas/compositor** | Mutter | KWin | Xfwm4 |
| **Protocolo predeterminado** | Wayland | Wayland | X11 (Wayland experimental) |
| **RAM en reposo (aprox.)** | ~1,2 GB | ~400–600 MB | ~250 MB |
| **Nivel de personalización** | Moderado | Muy alto (500+ opciones) | Moderado-alto |
| **Ideal para** | Hardware moderno, usuarios nuevos | Power users, hardware moderno | Hardware antiguo, usuarios avanzados |
| **Distribuciones que lo incluyen por defecto** | Ubuntu, Fedora, Debian, RHEL | Kubuntu, openSUSE, KDE neon | Xubuntu, MX Linux, Manjaro Xfce, Kali Linux |
| **Gestor de archivos** | Nautilus (Files) | Dolphin | Thunar |
| **Soporte de accesibilidad** | Muy completo (Orca, AT-SPI) | Completo | Básico |

---

## 6. Referencias

1. **X Window System** — Wikipedia. https://en.wikipedia.org/wiki/X_Window_System
2. **What Is X11?** — Baeldung on Linux. https://www.baeldung.com/linux/x11
3. **Xorg** — ArchWiki. https://wiki.archlinux.org/title/Xorg
4. **Wayland vs X11: Modern Display Server Architecture** — Abhik Sarkar. https://www.abhik.ai/concepts/linux/wayland-x11
5. **Linux Display Servers And Protocols Explained** — Linuxiac. https://linuxiac.com/xorg-x11-wayland-linux-display-servers-and-protocols-explained/
6. **GNOME** — Wikipedia. https://en.wikipedia.org/wiki/GNOME
7. **GNOME Desktop's Ambitious 50.0 Release** — WebProNews. https://www.webpronews.com/gnome-desktops-ambitious-50-0-release-signals-major-shift-in-linux-display-architecture/
8. **Top Linux Desktop Environments In 2026** — CommandLinux. https://commandlinux.com/statistics/linux-desktop-environments/
9. **KDE Plasma** — Wikipedia. https://en.wikipedia.org/wiki/KDE_Plasma
10. **KDE Plasma 6** — Wikipedia. https://en.wikipedia.org/wiki/KDE_Plasma_6
11. **KDE Plasma 6.5 Released** — 9to5Linux. https://9to5linux.com/kde-plasma-6-5-desktop-environment-officially-released-this-is-whats-new
12. **Why 2026 is officially the year of the KDE Linux desktop** — MakeUseOf. https://www.makeuseof.com/why-2026-is-officially-the-year-of-the-kde-linux-desktop/
13. **Plasma Desktop** — KDE Community. https://kde.org/plasma-desktop/
14. **Xfce Desktop Environment** — Sitio oficial. https://www.xfce.org/
15. **Xfce** — Wikipedia. https://en.wikipedia.org/wiki/Xfce
16. **Xfce 4.20 Released with Experimental Wayland Support** — Tux Machines. https://news.tuxmachines.org/n/2024/12/15/Xfce_4_20_Desktop_Environment_Released_with_Experimental_Waylan.shtml
17. **Promising Progress Xfce's Wayland Roadmap** — It's FOSS. https://itsfoss.gitlab.io/post/promising-progress-xfces-wayland-roadmap-updates-of-2024/