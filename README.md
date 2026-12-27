<div align="center">

# `ishyznn-del` (`hyznnh`)
**Systems Architect • Full-Stack & Game Developer • Linux SysAdmin & Homelab Engineer • Competitive Tech Lead**

🇨🇷 Costa Rica • 13 y/o Self-Taught Developer • 🇬🇧 English C1 Certified

[English](#-english) • [Español](#-español)

</div>

---

## 🇺🇸 English

### 👋 About Me
I am a **13-year-old self-taught software architect, game/web developer, and Linux systems administrator** from Costa Rica, fluent in **English (C1 level)** and native in Spanish. My work focuses on designing high-performance architectures, solving real-world scalability bottlenecks, and building complex interactive worlds and live-event applications from scratch.

Rather than just memorizing syntax, I approach development from an **engineering and systems-design perspective**: defining state machines, optimizing CPU/memory budgets, managing networks, and leading teams under competitive pressure.

---

### 🧠 Engineering Philosophy & Workflow
* **Architecture First, Execution Second:** Before a single line of code is written, I map out state machines, data structures, tick intervals, memory footprints, and edge cases.
* **AI-Assisted Engineering vs. "Vibe Coding":** I use AI strictly as a high-speed compiler and syntax accelerator for personal projects—never as a crutch. Every system design, logic gate, performance optimization, and manual debugging pass is engineered and audited by me. In competitive programming and infrastructure administration, I build and deploy 100% manually without AI.
* **Obsession with Optimization:** Whether running a massive multiplayer server, a live stage application, or a 2D game engine, everything is built around **TPS, MSPT, logical frustum culling, distance-squared checks, and staggered tick execution** so thousands of entities run smoothly without frame drops.
* **Self-Taught & Peer Mentor:** Everything I know comes from building real systems, breaking them, fixing them, and teaching other developers how to think logically.

---

### 🚀 Featured Projects & Technical Architecture

#### ⛏️ FullBoxLand 4 — Massive Narrative Minecraft Server (Java + Bedrock)
A living survival, exploration, and mystery world inspired by the geography, mountains, coffee plantations, and cultural identity of **Santiago de Puriscal**, engineered for seamless cross-play between **Java Edition and Bedrock Edition** without requiring client-side mods.

* **Production Scale Achieved:**
  * **3,000+ active custom NPCs** distributed across **28 distinct settlements** (including *Dillas* and *Santiago*) and vast exterior biomes (roads, forests, mountains, ruins, and crypts).
  * **5,000+ secondary activities**, dynamic rumor networks, local economies, weather/time-based routines, and environmental storytelling designed so the world feels alive even when players ignore linear quests.
* **Custom Unified Core & Optimization Mod (`FullboxlandCore`):**
  * Built a custom core plugin/mod that bridges and unifies **Paper/Purpur, Geyser, Floodgate, Citizens, BetonQuest, MythicMobs, and WorldGuard** into a single cohesive architecture.
  * **Per-Player Visibility & Line-of-Sight Culling Engine:** To sustain 3,000+ NPCs without degrading server TPS/MSPT, I designed an individual per-player state engine evaluating view angles (FOV + margin), squared distances, wall occlusion (line-of-sight), and staggered tick intervals. Unobserved NPCs are dynamically despawned and their AI hibernated; one player can interact with an NPC while another player behind a wall or looking away doesn't even load the entity.
  * **True Cross-Platform UX:** Native Paper dialogue windows for Java players paired with Bedrock-native Forms for mobile/console players, backed by UUID-based state persistence across server restarts and disconnects.

#### 🎤 [`concursillo`](https://github.com) — Live Event & Stage Competition Web Platform (Full-Stack JS / Node)
A modular, real-time web application built to manage and broadcast live competitions, stage displays, and interactive audience/participant flows.

* **Multi-View Architecture:**
  * **Control & Moderation Panel (`admin.html`, `admin.js`, `admin-social.css`):** Dedicated operator dashboard to control live states, rounds, media, and social interactions in real time.
  * **Live Stage Display (`pantalla.html`, `stage.js`, `stage-theme.css`):** Full-screen broadcast/projector interface with dynamic theming and built-in interactive onboarding (`tutorial-pantalla.js`).
  * **Backend & Audio/Media Engine (`api/`, `sfx.js`, `photos.js`, `shared.js`):** Node.js backend API paired with synchronized sound effects (`sfx.js`), photo/media handling, and shared state modules.

#### 🎮 Indie Game Development (Godot Engine / GDScript / Python)
* **Current Project — Post-*Evangelion* 2D Atmospheric Game:** Developing a 2D narrative and survival game set in the aftermath of the Third Impact. Focused on environmental storytelling, submerged urban ruins, psychological tension, critical resource management, and mechanics inspired by synchronization and isolation.
* **Massive Entity Optimization in Godot:** Engineered a 3-tier entity state machine (*Active in Camera / Standby within 30-block Proximity / Deep Hibernation*) utilizing staggered **20-tick** evaluations (~3 checks/sec at 60 FPS) with randomized initial tick offsets to prevent CPU spikes (*stutter*) when handling 3,000+ simultaneous NPCs.
* **Local Industry Recognition:** In contact and consideration with Costa Rican indie studio **Bear Sneeze** (creators of *Don Memo*) for upcoming national game development projects.
* **Indie Publishing:** Preparing playable prototypes and releases for **itch.io**.

#### 🖥️ Linux Infrastructure, Networking & Self-Hosted Homelab
* **100% Manual Homelab Architecture:** Built, configured, and maintain a physical home server (**Homelab**) completely from scratch without AI assistance, hosting multiplayer game servers (including *FullBoxLand 4*), web apps, and internal services.
* **Remote Administration & Tunneling:** Configured secure remote access, port management, firewalls, and multi-device tunneling to monitor, deploy updates, and reboot production servers from both my main workstation and my mobile phone outside my local network.
* **Daily Driver & Workflow:** Power user of **CachyOS** (Arch Linux distribution tuned for low-latency performance) running **Omarchy**, operating heavily in terminal environments with **advanced touch-typing speed** across both desktop keyboards and mobile devices.

---

### 🏆 Leadership, Competitive Tech & Recognition

* **Overall Institutional Tech & Programming Lead:** As a 7th-grade student (first year of high school), I serve as the **overall team leader** for my entire school's competitive tech delegation (~10 students), managing project strategy (*what gets built, when it ships, and who executes each module*) alongside core programming.
* **Top 16 Nationally (Out of 300 Schools):** Led my school's team to place in the **Top 16 out of 300 competing institutions nationwide**, directing technical architecture and solving problems live under tournament pressure.
* **Competitive Sumobot Robotics:** Selected while still in elementary school (age 12) to compete alongside—and lead—teams of 17-year-old high school students in high-stakes autonomous Sumobot tournaments.
* **Programming Mentor:** Trained fellow students from scratch in **Python**, algorithmic thinking, code reading, and structured problem-solving to strengthen our competitive roster.
* **Public Sector Recognition:** My technical portfolio and systems architecture were reviewed with interest by the Head of IT at Costa Rica's **Ministry of Public Works and Transport (MOPT)**.

---

### 🛠️ Technical Stack & Environment

| Domain | Technologies & Tools |
| :--- | :--- |
| **Languages** | Python, GDScript, JavaScript (ES6+), Java (Paper/Spigot API), HTML5 / CSS3, Bash |
| **Frameworks & Engines** | Godot Engine (2D/3D), Node.js, State Machines, Web Audio/SFX, OBS Studio, CapCut |
| **Minecraft Ecosystem** | Paper, Purpur, Geyser, Floodgate, Citizens, BetonQuest, MythicMobs, WorldEdit, WorldGuard |
| **OS & Infrastructure** | Linux (**CachyOS / Arch**, **Omarchy**), Homelab Administration, SSH, Network Tunneling, SQLite, YAML |
| **Engineering Concepts** | Tick-based Optimization, Logical Frustum Culling, Squared-Distance Math, UUID Persistence, Manual Debugging |
| **Communication** | Spanish (Native), **English (C1 Advanced)**, Technical Documentation, Team Leadership |

---

### 📌 Roadmap & Goals
* [ ] Release playable prototypes and my post-*Evangelion* 2D game on **itch.io**.
* [ ] Open-source generalized MIT-licensed versions of my **Godot 3,000-NPC Tick Optimizer** and **Paper/Purpur Proximity Culling Engine**.
* [ ] Launch the next season of **FullBoxLand 4**, expanding *La Ruptura* lore, custom herbs, relics, and cooperative dungeons.
* [ ] Lead my school's competitive tech team to a national podium finish.

---
---

## 🇪🇸 Español

### 👋 Sobre Mí
Soy un **arquitecto de software, desarrollador de videojuegos/web y administrador de sistemas Linux autodidacta de 13 años** en Costa Rica, con nivel **C1 avanzado en inglés** y español nativo. Mi enfoque se centra en diseñar arquitecturas de alto rendimiento, resolver cuellos de botella reales de escalabilidad y construir tanto mundos interactivos complejos como aplicaciones para eventos en vivo desde cero.

Más allá de memorizar sintaxis, abordo el desarrollo desde la **ingeniería y el diseño de sistemas**: defino máquinas de estados, optimizo el consumo de CPU y memoria, administro redes y lidero equipos bajo presión competitiva.

---

### 🧠 Filosofía de Ingeniería y Flujo de Trabajo
* **Arquitectura primero, código después:** Antes de escribir o generar una sola línea, defino las máquinas de estados, estructuras de datos, intervalos de *ticks*, impacto en memoria y casos límite.
* **Ingeniería Asistida por IA vs. "Vibe Coding":** Utilizo la IA estrictamente como un compilador rápido y acelerador de sintaxis para proyectos personales, nunca como muleta. Cada arquitectura, lógica, optimización y depuración manual (*debugging*) es diseñada y auditada por mí. En programación competitiva e infraestructura de servidores trabajo 100 % a mano sin IA.
* **Obsesión por el Rendimiento:** Tanto en servidores multijugador masivos como en aplicaciones de escenario o motores 2D, todo gira en torno a **TPS, MSPT, *frustum culling* lógico, distancias al cuadrado y ejecución escalonada por *ticks*** para sostener miles de entidades sin caídas de rendimiento.
* **Autodidacta y Mentor:** Todo lo que sé proviene de construir sistemas reales desde cero, romperlos, depurarlos y enseñar lógica de programación a otros desarrolladores.

---

### 🚀 Proyectos Destacados y Arquitectura Técnica

#### ⛏️ FullBoxLand 4 — Servidor Narrativo Masivo de Minecraft (Java + Bedrock)
Un mundo vivo de supervivencia, exploración, misterio y decisiones inspirado en la geografía, montañas, cafetales e identidad cultural de **Santiago de Puriscal**, diseñado para juego cruzado fluido entre **Java Edition y Bedrock Edition** sin exigir mods obligatorios al cliente.

* **Escala Alcanzada en Producción:**
  * **Más de 3.000 NPCs activos personalizados** distribuidos en **28 localidades** (incluyendo *Dillas* y *Santiago*) y zonas exteriores (caminos, bosques, montañas, ruinas y criptas).
  * **Más de 5.000 actividades secundarias**, redes de rumores dinámicos, economías locales, rutinas por horario y clima, y narrativa ambiental diseñada para que el mundo tenga vida propia sin depender de una campaña lineal.
* **Core Unificado y Mod de Optimización Propio (`FullboxlandCore`):**
  * Desarrollé un núcleo propio que conecta y unifica **Paper/Purpur, Geyser, Floodgate, Citizens, BetonQuest, MythicMobs y WorldGuard** en una sola arquitectura cohesiva.
  * **Motor Individual de Visibilidad y Línea de Visión por Jugador:** Para sostener más de 3.000 NPCs sin degradar los *TPS* ni el *MSPT*, diseñé un motor de estados por jugador que evalúa ángulo de mirada (FOV + margen), distancia al cuadrado, oclusión detrás de paredes (línea de visión) y comprobaciones escalonadas por *ticks*. Los NPCs que nadie observa se retiran dinámicamente y su IA entra en hibernación; un jugador puede interactuar con un personaje mientras otro detrás de un muro o mirando hacia otro lado ni siquiera carga la entidad.
  * **Experiencia Multiplataforma Real:** Ventanas de diálogo nativas en Paper para jugadores de Java combinadas con Formularios nativos para Bedrock (móvil/consola), con persistencia de progreso por UUID ante reinicios y desconexiones.

#### 🎤 [`concursillo`](https://github.com) — Plataforma Web para Eventos y Concursos en Vivo (Full-Stack JS / Node)
Aplicación web modular en tiempo real diseñada para gestionar y proyectar concursos en vivo, pantallas de escenario e interacciones dinámicas con participantes y público.

* **Arquitectura Multivista:**
  * **Panel de Control y Moderación (`admin.html`, `admin.js`, `admin-social.css`):** Interfaz de operador para gestionar estados en vivo, rondas, contenido multimedia e interacciones sociales en tiempo real.
  * **Pantalla de Escenario (`pantalla.html`, `stage.js`, `stage-theme.css`):** Vista de proyección a pantalla completa con temas visuales dinámicos y sistema integrado de inducción interactiva (`tutorial-pantalla.js`).
  * **Backend y Motor de Audio/Multimedia (`api/`, `sfx.js`, `photos.js`, `shared.js`):** API en Node.js conectada con efectos de sonido sincronizados (`sfx.js`), gestión de fotografías y módulos de estado compartido.

#### 🎮 Desarrollo de Videojuegos Indie (Godot Engine / GDScript / Python)
* **Proyecto Actual — Juego Atmosférico 2D Post-*Evangelion*:** Desarrollo de un videojuego narrativo y de supervivencia en 2D ambientado tras los eventos del Tercer Impacto. Enfocado en narrativa ambiental, ruinas urbanas sumergidas, tensión psicológica, gestión crítica de recursos y mecánicas inspiradas en la sincronización y el aislamiento.
* **Optimización Masiva de Entidades en Godot:** Implementación de una máquina de estados de 3 niveles (*Activo en Cámara / En Espera a un radio de 30 bloques / Hibernación Profunda*) mediante comprobaciones escalonadas cada **20 *ticks*** (~3 revisiones/seg a 60 FPS) con desfases iniciales aleatorios para evitar picos de CPU (*stutter*) al manejar más de 3.000 NPCs simultáneos.
* **Proyección en la Industria Local:** En contacto y consideración con el estudio independiente costarricense **Bear Sneeze** (creadores de *Don Memo*) para futuros proyectos de desarrollo nacional.
* **Publicación Indie:** Preparando prototipos jugables y lanzamientos para **itch.io**.

#### 🖥️ Infraestructura Linux, Redes y Homelab Propio
* **Arquitectura Homelab 100 % Manual:** Construí, configuré y administro un servidor físico en casa (**Homelab**) completamente desde cero sin asistencia de IA, hospedando servidores multijugador (incluyendo *FullBoxLand 4*), aplicaciones web y servicios internos.
* **Administración Remota y Túneles:** Configuración de acceso remoto seguro, gestión de puertos, firewalls y túneles multiplataforma para monitorear, desplegar actualizaciones y reiniciar servidores de producción tanto desde mi PC principal como desde mi teléfono móvil fuera de mi red local.
* **Entorno Diario y Flujo de Trabajo:** Usuario avanzado de **CachyOS** (distribución basada en Arch Linux optimizada para baja latencia y alto rendimiento) con **Omarchy**, operando directamente en terminal con **mecanografía avanzada** tanto en teclado de PC como en dispositivo móvil.

---

### 🏆 Liderazgo, Competencias Tecnológicas y Reconocimientos

* **Líder General de Tecnología y Programación (Colegio):** Estando en primer año de secundaria (séptimo año), soy el **líder general** de toda la delegación competitiva de tecnología de mi institución (~10 estudiantes), dirigiendo la planificación (*qué se hace, cuándo se hace y quién lo ejecuta*) junto con el desarrollo técnico.
* **Top 16 Nacional (de 300 Colegios):** Lideré al equipo de mi colegio hasta ubicarnos entre los **16 mejores de 300 instituciones a nivel nacional**, dirigiendo la arquitectura técnica y resolviendo problemas en vivo bajo presión de torneo.
* **Robótica Competitiva Sumobot:** Seleccionado estando aún en primaria (12 años) para competir junto a—y dirigir—equipos de estudiantes de secundaria de hasta 17 años en torneos autónomos de Sumobot de alta presión.
* **Mentor de Programación:** He capacitado desde cero a compañeros de equipo en **Python**, pensamiento algorítmico, lectura de código y resolución estructurada de problemas para elevar el nivel competitivo del grupo.
* **Reconocimiento en el Sector Público:** Mi portafolio técnico y arquitectura de sistemas fueron revisados con interés por la jefatura del departamento de informática del **Ministerio de Obras Públicas y Transportes (MOPT)**.

---

### 🛠️ Stack Tecnológico y Entorno

| Área | Tecnologías y Herramientas |
| :--- | :--- |
| **Lenguajes** | Python, GDScript, JavaScript (ES6+), Java (Paper/Spigot API), HTML5 / CSS3, Bash |
| **Motores y Multimedia** | Godot Engine (2D/3D), Node.js, Máquinas de Estados, Audio Web/SFX, OBS Studio, CapCut |
| **Ecosistema Minecraft** | Paper, Purpur, Geyser, Floodgate, Citizens, BetonQuest, MythicMobs, WorldEdit, WorldGuard |
| **SO e Infraestructura** | Linux (**CachyOS / Arch**, **Omarchy**), Administración de Homelab, SSH, Túneles de Red, SQLite, YAML |
| **Conceptos de Ingeniería** | Optimización por *Ticks*, *Frustum Culling* Lógico, Matemáticas de Distancia al Cuadrado, Persistencia UUID, *Debugging* Manual |
| **Idiomas y Liderazgo** | Español (Nativo), **Inglés (C1 Avanzado)**, Documentación Técnica, Dirección de Equipos |

---

### 📌 Hoja de Ruta y Metas
* [ ] Publicar prototipos jugables y mi juego 2D post-*Evangelion* en **itch.io**.
* [ ] Liberar versiones *open source* bajo licencia MIT de mi **Optimizador de 3.000 NPCs por Ticks en Godot** y mi **Motor de Oclusión por Proximidad para Paper/Purpur**.
* [ ] Lanzar la siguiente temporada de **FullBoxLand 4**, expandiendo el lore de *La Ruptura*, hierbas personalizadas, reliquias y mazmorras cooperativas.
* [ ] Llevar al equipo competitivo de mi colegio al podio nacional.
