<div align="center">

# hyznnh · ishyznn-del

**Systems design · Full-stack development · Game development · Linux infrastructure**

🇨🇷 Costa Rica | Self-taught developer | Spanish (native) · English (C1 certified)

[English](#english) · [Español](#español) · [Repositories](https://github.com/ishyznn-del?tab=repositories)

</div>

---

## English

I build interactive systems, multiplayer worlds, and self-hosted infrastructure with an engineering-first mindset. My interests are architecture, performance optimization, state management, and technical leadership.

### Featured projects

| Project | Focus | Status |
| --- | --- | --- |
| [Concursillo](https://github.com/ishyznn-del/concursillo) | Real-time event platform · JavaScript / Node.js | Public source code |
| [FullBoxLand 4](https://github.com/ishyznn-del/Fullboxland-4) | Narrative Minecraft server · Java + Bedrock | In development; source release pending |
| Atmospheric 2D game | Narrative survival · Godot / GDScript | Prototype in development |
| Linux homelab | Self-hosting · Networking · Remote administration | Personal infrastructure |

#### Concursillo — Live competition platform

A multi-view web application for operating live competitions and stage presentations.

- [Administrator interface](https://github.com/ishyznn-del/concursillo/blob/main/admin.js) for rounds, media, and event control.
- [Stage display](https://github.com/ishyznn-del/concursillo/blob/main/stage.js) for projector views and synchronized presentation.
- [Backend API](https://github.com/ishyznn-del/concursillo/tree/main/api) and [shared state](https://github.com/ishyznn-del/concursillo/blob/main/shared.js).
- Dedicated modules for photos, sound effects, theming, and interactive onboarding.

#### FullBoxLand 4 — Narrative multiplayer world

An exploration and survival world with custom NPCs, quests, local economies, cooperative content, and support for Minecraft Java and Bedrock clients.

**Engineering focus**

- Custom `FullboxlandCore` integration with the Paper/Purpur plugin ecosystem.
- Per-player NPC visibility using field of view, squared-distance checks, and line-of-sight occlusion.
- Staggered tick scheduling and AI hibernation for inactive entities.
- Persistent player state and platform-specific dialogue interfaces.

The architecture is designed around a world with more than 3,000 custom NPCs. The world-building scope includes thousands of secondary activities; public benchmarks and a playable demonstration are pending.

#### Godot — Atmospheric 2D survival game

An experimental narrative project exploring environmental storytelling, isolation, resource management, and large-scale entity simulation. The entity lifecycle uses three states: **active**, **standby**, and **hibernating**, with staggered evaluations to distribute CPU workload.

#### Linux homelab

I build and maintain a self-hosted environment for game servers, web services, and remote administration. My daily workstation runs CachyOS (Arch Linux) with Omarchy. I work with SSH, network tunneling, firewalls, Linux administration, and service deployment.

### Leadership & achievements

- **National Top 16 out of 300 schools** in a technology competition, leading technical strategy and development.
- Lead a competitive technology delegation of approximately ten students.
- Experience in competitive Sumobot robotics and mentoring peers in Python and algorithmic problem-solving.
- My technical portfolio has been reviewed by IT professionals in Costa Rica's public sector.

### Technical stack

| Area | Technologies |
| --- | --- |
| Development | Python, JavaScript, Java, GDScript, HTML, CSS, Bash |
| Platforms | Node.js, Godot, Paper/Purpur, Geyser, Floodgate |
| Minecraft tools | Citizens, BetonQuest, MythicMobs, WorldGuard, WorldEdit |
| Infrastructure | Linux, SSH, SQLite, YAML, homelab administration |
| Engineering | State machines, tick scheduling, culling, profiling, persistence |

### How I work

- **Architecture first:** define requirements, system states, interfaces, and edge cases before implementation.
- **Performance by design:** consider CPU time, memory usage, and workload distribution.
- **AI-assisted development:** use AI for implementation support while retaining responsibility for design, review, testing, and debugging.
- **Continuous learning:** build, measure, document, improve, and share what I learn.

### Roadmap & evidence

- [ ] Publish screenshots and a demo of Concursillo.
- [ ] Document FullBoxLandCore and publish a reproducible NPC benchmark (TPS, MSPT, memory, player count, hardware, and configuration).
- [ ] Benchmark Godot entity scheduling (frame time, CPU cost, and active entity count).
- [ ] Release reusable optimization modules under the MIT license.
- [ ] Publish playable game prototypes on itch.io.
- [ ] Continue developing FullBoxLand 4 and competing in technology events.

---

## Español

Soy un desarrollador autodidacta de Costa Rica interesado en arquitectura de sistemas, desarrollo web y videojuegos, optimización e infraestructura Linux.

### Proyectos destacados

| Proyecto | Enfoque | Estado |
| --- | --- | --- |
| [Concursillo](https://github.com/ishyznn-del/concursillo) | Plataforma de eventos en tiempo real | Código fuente público |
| [FullBoxLand 4](https://github.com/ishyznn-del/Fullboxland-4) | Servidor narrativo Minecraft Java + Bedrock | En desarrollo; publicación del código pendiente |
| Videojuego atmosférico 2D | Supervivencia narrativa en Godot | Prototipo en desarrollo |
| Homelab Linux | Autoalojamiento y administración de servicios | Infraestructura personal |

#### Concursillo

Aplicación web multivista para gestionar competencias en vivo. Incluye un [panel administrativo](https://github.com/ishyznn-del/concursillo/blob/main/admin.js), una [pantalla de escenario](https://github.com/ishyznn-del/concursillo/blob/main/stage.js), una [API](https://github.com/ishyznn-del/concursillo/tree/main/api) y módulos de estado compartido, audio y multimedia.

#### FullBoxLand 4

Mundo de exploración, supervivencia y misterio con NPCs personalizados, economías, misiones y contenido cooperativo. El núcleo `FullboxlandCore` integra el ecosistema de plugins de Paper/Purpur con compatibilidad Java y Bedrock.

Su arquitectura busca controlar la carga de entidades mediante visibilidad por jugador, oclusión, distancias al cuadrado, intervalos de ticks escalonados, hibernación de IA y persistencia de progreso.

El diseño contempla más de 3.000 NPCs personalizados y miles de actividades secundarias. La publicación de benchmarks y demostraciones jugables está pendiente.

#### Desarrollo de videojuegos y homelab

Desarrollo un prototipo narrativo de supervivencia en Godot con una máquina de estados para gestionar entidades activas, en espera y en hibernación. También administro mi propia infraestructura Linux para alojar servidores y aplicaciones.

### Liderazgo y logros

- **Top 16 nacional entre 300 colegios** en una competencia tecnológica, liderando la estrategia y el desarrollo técnico.
- Liderazgo de una delegación competitiva de aproximadamente diez estudiantes.
- Experiencia en robótica competitiva Sumobot y mentoría de Python.
- Portafolio técnico revisado por profesionales de informática del sector público costarricense.

### Tecnologías

**Desarrollo:** Python, JavaScript, Java, GDScript, HTML/CSS y Bash.

**Sistemas:** Node.js, Godot, Paper/Purpur, Geyser, Floodgate, Linux (CachyOS/Arch), SSH, SQLite y YAML.

**Ingeniería:** máquinas de estados, profiling, optimización por ticks, culling y persistencia.

### Filosofía y próximos pasos

Diseño primero la arquitectura, defino los límites de rendimiento y reviso los resultados. Utilizo IA como herramienta de apoyo al desarrollo, manteniendo la responsabilidad sobre el diseño, la revisión, las pruebas y la depuración.

Mis siguientes objetivos son publicar demostraciones, documentar benchmarks reproducibles, liberar componentes reutilizables bajo licencia MIT y continuar desarrollando mis proyectos.

---

<div align="center">

**Build · Measure · Improve**

[Explore my repositories / Explorar mis repositorios](https://github.com/ishyznn-del?tab=repositories)

</div>
