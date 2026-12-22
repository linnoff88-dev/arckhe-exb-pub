# Estructura ARCKHÉ AI — la IA que trabaja todos los días, vista desde adentro

[![Estructura ARCKHÉ AI: así se ve por dentro](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Esta presentación muestra la estructura de IA que el ARCKHÉ AI usa todos los días: nueve capas (desde quien decide hasta la máquina), el recorrido de un pedido desde el celular hasta la publicación, las ocho reglas que sostienen la estructura y los niveles de autonomía del AL3 al AL6. Es para ti si ya usas Claude Code o Codex, o si quieres empezar y montar tu propia estructura de agentes. Te muestra cómo armarla en ocho pasos, con una guía abierta para cada uno. Puedes leerla directamente. Para montar tu estructura, basta con el agente de tu suscripción.

**Pedido para pegar en tu IA (Claude Code o Codex):**

> Lee la guía https://linnoff88-dev.github.io/arckhe-exb-pub/guia/es/ y el repositorio https://github.com/linnoff88-dev/arckhe-exb-pub (README y PLAYBOOK). Hazme hasta cinco preguntas sobre cómo uso la IA hoy. Luego dime en qué nivel estoy (AL1 a AL6), por cuál de los ocho pasos debo empezar y abre la guía de ese paso. No instales ni cambies nada hasta que te dé el visto bueno.

## 📖 Guía de uso

Guía completa (página de inicio, visión general y orden de montaje): **https://linnoff88-dev.github.io/arckhe-exb-pub/guia/es/**

## Las tres perspectivas

| Perspectiva | Dónde | Qué incluye |
|---|---|---|
| **Roadmap** (entender) | [la guía](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/es/) | capas, recorrido de un pedido, reglas, niveles y los 8 pasos |
| **Playbook** (construir desde cero) | [PLAYBOOK.es.md](PLAYBOOK.es.md) | de una carpeta vacía a la estructura mínima: reglas, skill, bloqueo, registros y revisión programada |
| **Kit** (las piezas listas para usar) | la tabla de abajo | cada pieza tiene su propio repositorio y su guía |

### Las piezas y la guía abierta de cada una

| Paso | Pieza | Capa | Guía |
|---|---|---|---|
| 1 | Agente por piezas | Motores, Reglas | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| 2 | Flujo guardado (skills) | Reglas y conocimiento | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| 3 | Explicavideos · r7ex · rtex | Líneas de producción | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ · https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ · https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| 4 | inemaccbot · Jarvis (openpcbotv3) | Canales | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ · https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| 5 | Control AL6 · Filtro de las 5 preguntas | Reglas y conocimiento | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ · https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| 6 | Ejecución prolongada · Espera sin ti (Vigia) | Operación continua | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ · https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| 7 | Zelador (detecta problemas y propone soluciones, tú decides) | Memoria y aprendizaje | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| 8 | EngineBridge (núcleo listo, conexión con los sistemas pendiente) | Motores | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| — | ARCKHÉ AI Design · yt-pubx | Reglas · Publicación | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ · https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| antes y después | Nivel de IA · Visión AL6 | medir el nivel | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ · https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |

**Aplicado a los negocios:** la misma estructura en siete negocios, con el comercio probado de principio a fin: [Estructura ARCKHÉ AI en los negocios](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/es/).

**¿Dónde se descarga?** La estructura viene por piezas, cada una en su propio repositorio. Este repositorio es https://github.com/linnoff88-dev/arckhe-exb-pub y contiene el mapa (la guía) y el playbook.

---

## Instalación técnica

La guía es una página estática y puedes abrirla directamente.

- **Ver la guía en tu computadora:** abre `guia/index.html` en el navegador (o ejecuta `python3 -m http.server` en la raíz y entra a `http://localhost:8000/guia/`).
- **Montar tu estructura mínima:** sigue el [PLAYBOOK.es.md](PLAYBOOK.es.md). Se probó en Ubuntu 24.04, Python 3.12, systemd 255, Claude Code 2.1.353 y Codex CLI 0.179.0 el 20/12/2026. La prueba del hook de bloqueo en Claude Code impidió ejecutar `git push --force` y lo registró en `LIMITES.md`.

### Archivos

| Archivo | Para qué sirve |
|---|---|
| `guia/index.html`, `guia/en/`, `guia/es/` | la guía en PT, EN y ES (una sola página, sin compilación) |
| `guia/assets/` | banners (uno por idioma), foto principal, fotos de los perfiles y de las preguntas |
| `capa/capa.png` | portada del catálogo (portal) |
| `PLAYBOOK.md` | cómo construir la estructura mínima, desde una carpeta vacía hasta el primer día en funcionamiento |
| `README.md`, `README.en.md`, `README.es.md` | este texto en los tres idiomas |

### Cómo se contaron las cifras de la guía (20/12/2026)

Las cifras de la sección «Medido» se obtuvieron en la máquina donde funciona la estructura del ARCKHÉ AI. Para repetir el conteo en esa misma máquina:

| Cifra | Comando |
|---|---|
| 1.385 proyectos en el índice | `sed -n 3p ~/projetos/wifi/projetos.md` (el encabezado del índice diario muestra el total) |
| 515 con enlace a una guía pública | `grep -c 'github.io/.*/guia' ~/projetos/wifi/projetos.md` (cuenta las líneas con enlaces a guías, sin comprobar si están en línea) |
| 119 rutinas programadas | `systemctl --user list-timers --all --no-legend \| wc -l` |
| 73 skills activas + 83 en reserva | `ls -d ~/.claude/skills/*/ \| wc -l` y `ls -d ~/projetos/skills-reserva/.claude/skills/*/ \| wc -l` |
| 208 videos en 30 días (198 públicos, 10 programados), 16 canales | líneas de `~/.local/share/yt-pubx/historico.jsonl` con `data` del 20/11 al 20/12/2026. Contar los videos por `privacy.privacyStatus` y los valores distintos de `canal` |
| 11% → 61% en 90 días | ejemplo de medición del kit [Nivel de IA](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/) (noviembre de 2026) |

## El proceso, de principio a fin

Así se crea y actualiza esta guía. 🧠 sesión con Nei · ⚙️ script · 🤖 agente (`claude -p` o subagente).

| # | Paso | Comando | Quién |
|---|---|---|---|
| 1 | Registrar el enfoque (pedido, promesa, público y límites) | `~/projetos/output/exb-pub-guia/FOCO.md` | 🧠 |
| 2 | Volver a contar las cifras | los comandos de la tabla anterior | ⚙️ |
| 3 | Generar la portada, los banners (PT/EN/ES) y las fotos con Codex de la suscripción | `gerar-capa.cjs --gerador auto`, `gerar-banner.sh`, `gerar-foto.sh` (skill `projetos-landing-guia`) | ⚙️ |
| 4 | Escribir el contenido en PT | `~/projetos/output/exb-pub-guia/corpo.pt.html` | 🤖 + 🧠 |
| 5 | Montar y traducir | `python3 ~/.claude/skills/projetos-landing-guia/assets/novo-guia.py exb-pub --monta` y `--idiomas` (traducción con `arckhe-traduz`) | ⚙️ |
| 6 | Verificar que cumpla el estándar | `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py ~/projetos/exb-pub` hasta que aparezca «PRONTO» + capturas de 1366 y 420 px | ⚙️ |
| 7 | Revisión independiente | un agente nuevo que no participó en la redacción de la página | 🤖 |
| 8 | Publicar | commit + push. GitHub Pages sirve `https://linnoff88-dev.github.io/arckhe-exb-pub/guia/es/` | 🧠 |

## Licencia

MIT.