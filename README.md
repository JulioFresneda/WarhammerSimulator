# Pizarra de Combat Patrol — Warhammer 40,000 (10.ª edición)

Asistente táctico interactivo en **un solo archivo HTML autocontenido** (`index.html`), pensado para acompañar partidas reales en mesa de **Warhammer 40,000: Combat Patrol (10.ª edición)** sin instalar nada y con soporte offline.

Funciona tanto en escritorio (interfaz panorámica de dos columnas con mapa fijo) como en tablet y móvil.

---

## Capturas

### Selección de facciones y preparación
![Pantalla inicial de selección de facciones](screenshots/01-inicio.png)

### Tablero táctico panorámico + guía paso a paso
Mapa interactivo a escala real (`44" × 30"`), control de objetivos en tiempo real, **aros exteriores diferenciales** (dorado en objetivo, rojo pulsante en combate y doble aro si cumple ambos), anillos de alcance, inspección con doble clic y panel de acciones de la fase actual lado a lado.

![Batalla en terreno Marte con anillos de alcance y fase de disparo](screenshots/02-batalla-marte.png)

### Modo Demostración interactivo (partida de prueba animada)
Recorrido animado de **8 escenas** (Necrones vs Imperio T'au) que muestra cómo se desarrolla una partida real —despliegue, fases, *For the Greater Good*, *Reanimation Protocols*, fuego pesado, carga y combate cuerpo a cuerpo— con reproducción automática o paso a paso sin tocar tu partida guardada.

![Modo Demostración con partida de prueba animada](screenshots/06-demo.png)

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
- **Modo Aprendizaje y Modo Demostración:** explica en cada tirada *por qué* se necesita cada resultado, guía cada fase del turno (`Mando → Movimiento → Disparo → Carga → Combate → Fin`) e incluye una **partida de prueba animada de 8 escenas** accesible desde el inicio o desde **Ajustes**.
- **Mapa táctico `44" × 30"` con iconografía por rol y aros de estado:** peanas a escala real en pulgadas con **símbolos vectoriales por rol táctico** (Líder, Comandante Battlesuit, Línea de batalla, Asalto, Arma pesada/francotirador, Explorador, Melé pesado, Enjambre rápido, Andador de artillería y silueta cenital de Transporte con indicador de tropa embarcada), **aros exteriores de estado** (dorado en objetivo, rojo pulsante en combate, doble aro para ambos y borde magenta discontinuo en acobardamiento), doble clic para abrir la ficha completa de cualquier unidad, leyenda interactiva, regla de medición y detección automática de alcance, media distancia, trabado y control de objetivos (CO).
- **Efectos visuales y sonido opcional:** rayos de disparo, cortes cuerpo a cuerpo, pulsos de *Reanimation Protocols*, ondas de *Tank Shock* y *Deadly Demise*, partículas ambientales por bioma y efectos de sonido sintetizados mediante Web Audio API.
- **Guardado automático, Ajustes y Reglas de lectura rápida:** se guarda en `localStorage` del navegador, incluye pestaña de **Reglas** con jerarquía visual diferenciada por colores, botón independiente de **Ajustes** (Exportar/Importar JSON, tamaño de texto, Modo Demostración y reinicio) e historial de **Deshacer** (`Ctrl+Z`, hasta 60 pasos).

---

## Cómo usarlo

1. **En local:** descarga el repositorio y haz doble clic en [`index.html`](index.html).
2. **En móvil o tablet (GitHub Pages):** activa **Settings → Pages → Deploy from a branch (`main` / root)** en este repositorio para abrirlo desde cualquier navegador.

### Atajos útiles
- `Doble clic` en una unidad del mapa — Abre su ficha táctica completa sobre el tablero.
- `Esc` — Cierra la ventana emergente activa.
- `Ctrl + Z` — Deshace la última acción.
- `←` / `→` / `Espacio` (en Modo Demostración) — Cambia de escena o pausa/reanuda.
- Reiniciar partida: botón **Ajustes → Empezar una batalla nueva**.
