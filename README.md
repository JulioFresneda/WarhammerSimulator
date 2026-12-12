# Pizarra de Combat Patrol — Warhammer 40,000 (10.ª edición)

Asistente táctico interactivo en **un solo archivo HTML autocontenido** (`index.html`), pensado para acompañar partidas reales en mesa de **Warhammer 40,000: Combat Patrol (10.ª edición)** sin instalar nada y con soporte offline.

Funciona tanto en escritorio (interfaz panorámica de dos columnas con mapa fijo) como en tablet y móvil.

---

## Capturas

### Selección de facciones y preparación
![Pantalla inicial de selección de facciones](screenshots/01-inicio.png)

### Tablero táctico panorámico + guía paso a paso
Mapa interactivo a escala real (`44" × 30"`), control de objetivos en tiempo real, anillos de alcance, medición y panel de acciones de la fase actual lado a lado.

![Batalla en terreno Marte con anillos de alcance y fase de disparo](screenshots/02-batalla-marte.png)

### Secuencia de ataque híbrida (dados físicos o virtuales)
Calcula automáticamente modificadores, Fuego Rápido, cobertura, Impactos Letales, Heridas Devastadoras, Precisión y Command Re-roll. Puedes tirar dados digitales con un clic o introducir los resultados de tus dados reales.

![Ventana de secuencia de ataque con modo aprendizaje y dados](screenshots/03-ataque.png)

### Personalización de terrenos, animaciones y temas
Elige entre **9 biomas** (Auspex Táctico, Marte, Desierto, Bosque, Ciudad en Ruinas, Tundra Helada, Mundo Volcánico, Mundo Tumba y Cubierta de Nave), rejillas de medición, animaciones de disparos/combate/clima, 4 temas visuales y sonido táctico sintetizado opcional.

![Panel de personalización visual y efectos](screenshots/04-personalizacion.png)

### Gestión de ejércitos y heridas lado a lado
Control rápido de heridas por miniatura, estados (*Acobardada*, `+1 CO`, *En reserva*) y fichas completas de armas y habilidades.

![Pestaña de unidades comparando ambos ejércitos](screenshots/05-unidades.png)

---

## Facciones incluidas (10.ª edición)

- **Necrones — *Amonhotekh's Guard***
  - Overlord Amonhotekh (*Leader*, *Implacable Resilience*), 10 Necron Warriors (5 Gauss flayer + 5 Gauss reaper), 3 Skorpekh Destroyers (+ Plasmacyte), 3 Canoptek Scarab Swarms (*Deadly Demise 1*), Canoptek Doomstalker (*Deadly Demise D3*).
  - Regla de facción (*Reanimation Protocols*), Mejoras (*Overriding Control*, *Protocol of Resonant Focus*), Secundarias (*Reclaim and Dominate*, *Treasures of Aeons*) y Estratagemas.
- **Imperio T'au — *Sudden Dawn Cadre***
  - Commander Cloudspear (*Deep Strike*, *Weapon Support System*), 10 Breacher Team (*Breach and Clear*), 10 Pathfinder Team (*Scouts 7"*, *Grav-inhibitor Drone*, dividible por *Patrol Squads*), Devilfish (*Transporte 12*, *Deadly Demise D3*).
  - Regla de facción (*For the Greater Good*), Mejoras (*Electro-static Flares*, *Prototype Systems*), Secundarias (*Surprise Attack*, *Ethereal Edict*) y Estratagemas.

---

## Características principales

- **Cero dependencias:** abre `index.html` directamente en cualquier navegador moderno (o publícalo en **GitHub Pages** para usarlo desde móvil/tablet).
- **6 misiones oficiales de Combat Patrol (10.ª ed.):** *Clash of Patrols*, *Archeotech Recovery*, *Forward Outpost*, *Scorched Earth*, *Sweeping Raid* y *Display of Might*, con puntuación asistida según el mapa.
- **Modo Aprendizaje:** explica en cada tirada *por qué* se necesita cada resultado y guía cada fase del turno (`Mando → Movimiento → Disparo → Carga → Combate → Fin`).
- **Mapa táctico `44" × 30"` con iconografía por rol:** peanas a escala real en pulgadas con **símbolos vectoriales por rol táctico** (Líder, Comandante Battlesuit, Línea de batalla, Asalto, Arma pesada/francotirador, Explorador, Melé pesado, Enjambre rápido, Andador de artillería y silueta cenital de Transporte con indicador de tropa embarcada), anillos de vida por miniatura, leyenda interactiva, regla de medición y detección automática de alcance, media distancia, trabado y control de objetivos (CO).
- **Efectos visuales y sonido opcional:** rayos de disparo, cortes cuerpo a cuerpo, pulsos de *Reanimation Protocols*, ondas de *Tank Shock* y *Deadly Demise*, partículas ambientales por bioma y efectos de sonido sintetizados mediante Web Audio API.
- **Guardado automático y portable:** se guarda en `localStorage` del navegador, incluye historial de **Deshacer** (`Ctrl+Z`, hasta 60 pasos) y **Exportar / Importar partida en JSON**.

---

## Cómo usarlo

1. **En local:** descarga el repositorio y haz doble clic en [`index.html`](index.html).
2. **En móvil o tablet (GitHub Pages):** activa **Settings → Pages → Deploy from a branch (`main` / root)** en este repositorio para abrirlo desde cualquier navegador.

### Atajos útiles
- `Esc` — Cierra la ventana emergente activa.
- `Ctrl + Z` — Deshace la última acción.
- Reiniciar partida: **Reglas → Ajustes y gestión de partida → Empezar una batalla nueva**.
