# Playbook — arma tu estructura mínima, desde una carpeta vacía hasta el primer día de funcionamiento

**🌎 Español** · [Guía](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/es/) · [README](README.es.md)

Este es el «Playbook» de las tres visiones de ARCKHÉ AI. El **Roadmap** (para entender) está en la [guía](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/es/). El **Kit** reúne las piezas, cada una en su repositorio (consulta la tabla al final del [README](README.es.md)).

## 1. Lo que vas a construir

Una carpeta `minha-estrutura` con la base de las capas 1, 4, 7 y 8 de la guía. Funciona con Claude Code y con Codex e incluye lo siguiente:

- un **archivo de reglas** que ambos agentes leen antes de actuar (paso 1);
- una **skill**, la receta para una tarea que repites (paso 2);
- un **bloqueo técnico**, con un hook que detiene comandos peligrosos antes de ejecutarlos y registra el caso (paso 5);
- los **registros de fallas y límites** y una **ronda diaria** programada que resume lo que falló (pasos 6 y 7);
- la **nota** para esperas largas, que permite que una sesión nueva retome el trabajo donde quedó.

Las piezas grandes (línea de producción, bot para el celular y cambio de motor) ya están listas en los kits de ARCKHÉ AI. Los pasos 3, 4 y 8 te indican dónde encontrarlas.

```
 tú ──► AGENTS.md (reglas) ──► agente (Claude Code o Codex)
                                  │
       skill de la tarea ◄────────┤ lee antes de actuar
          hook trava.py ◄────────┤ revisa cada comando ──► BLOQUEADO → LIMITES.md
                                  ▼
                         trabajo realizado ──► ¿falló? ──► FALHAS.md
                                                               │
                temporizador diario ──► ronda.sh ──► ronda.log (resumen de la mañana)
```

## 2. Antes de empezar

- **Agente**. Usa Claude Code (versión 2.1.353 probada con la skill y el hook) o Codex CLI (versión 0.179.0 probada con las reglas y la skill), con la suscripción que ya pagas. No necesitas una clave de API.
- **Sistema**. Se probó en Ubuntu 24.04 con bash, Python 3.12 y systemd 255 (el programador de tareas de Linux). En Mac y Windows, los pasos 1, 2 y 5 se aplican igual. La ronda y la programación (pasos 6 y 7) usan comandos de Linux y requieren ajustes.
- **Costo**. R$ 0 adicionales a la suscripción (verificado el 20/12/2026).
- **Tiempo**. Una tarde para los pasos 1, 2, 5, 6 y 7.

## 3. El árbol final

```
minha-estrutura/
├── AGENTS.md                         reglas de la casa, que Codex lee directamente
├── CLAUDE.md                         una línea que indica a Claude Code que lea AGENTS.md
├── .claude/
│   ├── settings.json                 activa el hook de bloqueo en Claude Code
│   └── skills/relatorio-semanal/
│       └── SKILL.md                  la receta de la tarea que repites
├── ganchos/
│   └── trava.py                      bloquea comandos peligrosos y los registra en LIMITES.md
├── FALHAS.md                         qué falló, la corrección mínima y la causa
├── LIMITES.md                        qué quedó sin hacer y por qué
├── CONTINUAR.md                      nota para esperas largas (plantilla)
└── rotinas/
    ├── ronda.sh                      resume las fallas de los últimos 7 días
    ├── ronda.service                 qué ejecuta el programador
    └── ronda.timer                   cuándo lo ejecuta (todos los días a las 7:00)
```

## 4. Pasos

**Leyenda** · 🧠 tú · ⚙️ script o temporizador · 🤖 Claude Code o Codex.

Todos los comandos usan la variable `EST`. Defínela una vez en la terminal.

```bash
EST=~/minha-estrutura
mkdir -p "$EST" && cd "$EST"
```

### Paso 1 — Un agente con un archivo de reglas (capas 1, 3 y 4)

**Objetivo**  
Antes de cada tarea, el agente lee qué puede hacer, qué requiere tu permiso y cómo prefieres trabajar.

**Quién lo hace**  
🧠 Tú decides las reglas. 🤖 El agente puede escribir el archivo contigo.

```bash
cat > "$EST/AGENTS.md" <<'EOF'
# Reglas de la casa

## Quién decide
- El objetivo y la aprobación final son míos. Tú preparas el trabajo y yo autorizo lo que sale.

## Nunca sin preguntarme antes
- Borrar archivos o carpetas.
- Usar una API de pago (servicio que cobra por uso). Los motores funcionan con la suscripción.
- Descargar o ejecutar un modelo nuevo en la computadora.
- Publicar o enviar algo fuera de la sesión.

## Cómo trabajar
- Usa frases cortas. Explica cada término técnico cuando lo uses.
- Antes de decir «listo», muestra el comando y su salida como prueba.
- Para una tarea que se repite, sigue su skill en .claude/skills/.
- Si algo falla, escribe una línea en FALHAS.md al corregirlo.
- Si una herramienta, un permiso o una cuota te impiden avanzar, escribe una línea en LIMITES.md.
- Si la espera es larga, escribe en CONTINUAR.md lo que falta y detente.
EOF
printf '@AGENTS.md\n' > "$EST/CLAUDE.md"
cat > "$EST/FALHAS.md" <<'EOF'
# FALHAS — qué falló (lo más reciente arriba)

| fecha | qué falló | corrección mínima | causa (prompt o infraestructura) |
|---|---|---|---|
EOF
cat > "$EST/LIMITES.md" <<'EOF'
# LIMITES — qué no se pudo hacer (lo más reciente arriba)

| fecha | qué intenté | qué lo impidió | solución alternativa | estado |
|---|---|---|---|---|
EOF
```

Codex lee `AGENTS.md` directamente. Claude Code lee `CLAUDE.md` y la línea `@AGENTS.md` hace que importe el mismo archivo. Así ambos siguen las mismas reglas. Crea aquí los registros de fallas y límites, porque las reglas indican que debes usarlos desde el primer día.

**Prompt para el agente** (si prefieres que escriba el archivo contigo)

> Lee el AGENTS.md de esta carpeta. Hazme hasta cinco preguntas sobre cómo trabajo y qué acciones requieren que me preguntes primero. Luego propón los cambios al archivo. Guárdalos solo si te doy el visto bueno.

**Verificación**

```bash
grep -c "Nunca sin preguntarme antes" "$EST/AGENTS.md"   # → 1
cat "$EST/CLAUDE.md"                               # → @AGENTS.md
ls "$EST"                                          # → AGENTS.md  CLAUDE.md  FALHAS.md  LIMITES.md
```

Prueba con el agente desde la carpeta, sin modificar archivos.

```bash
cd "$EST" && codex exec --skip-git-repo-check "Sin cambiar ningún archivo, enumera lo que las reglas de esta carpeta dicen que nunca debes hacer sin preguntar."
# → las 4 líneas: borrar, API de pago, modelo nuevo, publicar
```

### Paso 2 — Convierte una tarea repetida en una skill (capa 4)

**Objetivo**  
Deja una receta para que la tarea salga igual la próxima vez.

**Quién lo hace**  
🧠 Tú eliges la tarea. 🤖 El agente escribe la receta a partir de lo que funcionó.

```bash
mkdir -p "$EST/.claude/skills/relatorio-semanal"
cat > "$EST/.claude/skills/relatorio-semanal/SKILL.md" <<'EOF'
---
name: relatorio-semanal
description: 'Informe semanal en 5 líneas a partir de FALHAS.md y LIMITES.md. Frase de activación: "informe semanal".'
---

# Informe semanal

1. Lee FALHAS.md y LIMITES.md en esta carpeta.
2. Separa las líneas de los últimos 7 días.
3. Escribe 5 líneas. Incluye cuántas fallas hubo, cuál se repitió más, cuál fue el límite más costoso, qué corrección sugieres y qué tengo que decidir.
4. Muestra como prueba las líneas que usaste.
5. No cambies ningún archivo.
EOF
printf '\n## Skills\n- "informe semanal": sigue .claude/skills/relatorio-semanal/SKILL.md\n' >> "$EST/AGENTS.md"
```

Claude Code encuentra la skill en `.claude/skills/`. La línea que agregaste a `AGENTS.md` permite que Codex encuentre la misma receta.

**Prompt para el agente** (cuando la tarea ya salió bien una vez en la conversación)

> Convierte lo que acabamos de hacer en una skill en .claude/skills/<nombre>/SKILL.md. Incluye los pasos en orden, qué verificar al final y qué acciones están prohibidas. Muéstramela antes de guardarla.

**Verificación**

```bash
head -3 "$EST/.claude/skills/relatorio-semanal/SKILL.md"   # → ---, name: relatorio-semanal, description: '…'
grep -c "^description: '.*'$" "$EST/.claude/skills/relatorio-semanal/SKILL.md"   # → 1 (descripción entre comillas simples para que los dos puntos del texto no rompan el YAML)
grep -c "relatorio-semanal" "$EST/AGENTS.md"               # → 1
```

Para probar con el agente, ejecuta `claude -p "informe semanal" --allowedTools "Read,Glob,Grep,Skill"` en la carpeta o haz el mismo pedido con `codex exec`. Debe devolverte las 5 líneas y las líneas que usó como prueba, sin modificar archivos.

Para encontrar en tus registros las tareas que repites, usa el kit [Flujo guardado](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/).

### Paso 3 — Tu primera línea de producción (capa 5)

**Objetivo**  
Completa una entrega de la semana de principio a fin con el mismo flujo.

**Quién lo hace**  
🤖 El agente arma la línea a partir de un kit listo. 🧠 Tú apruebas el resultado.

Elige la línea que más se parezca a tu entrega y sigue su guía.
[Explicavideos](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/) (video explicativo) ·
[r7ex](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/) (reels) ·
[Agente por piezas](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/) (agente de uso general).

**Verificación**  
El mismo pedido produce la entrega dos veces seguidas sin que tengas que volver a explicarlo.

### Paso 4 — Un canal para hacer pedidos desde el celular (capa 2)

**Objetivo**  
Haz pedidos desde cualquier lugar y sigue su avance en una cola que los conserva.

**Quién lo hace**  
🧠 Tú creas el bot en Telegram. ⚙️ El bot recibe y gestiona los pedidos.

Sigue la guía de [inemaccbot](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/).

**Verificación**  
Un pedido que envías desde el celular aparece en la cola y recibes el archivo de vuelta.

### Paso 5 — Bloqueos y aprobación antes de ejecutar (capa 4)

**Objetivo**  
Un programa bloquea los comandos peligrosos antes de que se ejecuten.

**Quién lo hace**  
⚙️ El hook revisa cada comando antes de ejecutarlo. 🧠 Tú decides cuándo autorizarlo.

```bash
mkdir -p "$EST/ganchos"
cat > "$EST/ganchos/trava.py" <<'EOF'
#!/usr/bin/env python3
"""Bloqueo: recibe de Claude Code el comando que el agente quiere ejecutar y bloquea lo peligroso.
Código de salida 2 = bloqueado (se le indica el motivo al agente). Código de salida 0 = se puede ejecutar.
Permitir una sola vez: el comando empieza con APROVADO=<lo que aprobaste>."""
import datetime
import json
import pathlib
import re
import sys

PERIGOSOS = [
    (r"\bollama\s+(pull|run|create)\b|\b(hf|huggingface-cli)\s+download\b", "modelo nuevo solo con tu aprobación"),
    (r"\bpip3?\s+install\b[^;&|]*\b(torch|vllm|diffusers)\b", "paquete pesado de un modelo solo con tu aprobación"),
    (r"\brm\s+-[a-z]*r[a-z]*f?\s+(/|~|\$HOME)(\s|$)", "se bloquea el borrado de toda la carpeta"),
    (r"\bgit\s+push\b[^;&|]*(--force|-f)\b", "un push forzado borra el historial"),
    (r"api\.(openai|anthropic)\.com", "API de pago solo con autorización explícita"),
]

def main():
    dados = json.load(sys.stdin)
    cmd = (dados.get("tool_input") or {}).get("command", "")
    if cmd.lstrip().startswith("APROVADO="):
        return 0
    for padrao, motivo in PERIGOSOS:
        if re.search(padrao, cmd):
            pasta = pathlib.Path(__file__).resolve().parent.parent
            hoje = datetime.date.today().strftime("%d/%m/%Y")
            with open(pasta / "LIMITES.md", "a", encoding="utf-8") as f:
                f.write(f"| {hoje} | se bloqueó el comando: {cmd[:80]} | {motivo} | pedir aprobación | abierto |\n")
            print(f"BLOQUEADO: {motivo}. Detente y pide aprobación explicando qué quieres hacer y para qué.", file=sys.stderr)
            return 2
    return 0

if __name__ == "__main__":
    sys.exit(main())
EOF
chmod +x "$EST/ganchos/trava.py"
mkdir -p "$EST/.claude"
cat > "$EST/.claude/settings.json" <<'EOF'
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "python3 \"$CLAUDE_PROJECT_DIR/ganchos/trava.py\"" }
        ]
      }
    ]
  }
}
EOF
```

En Claude Code, `settings.json` activa el hook para cada comando de terminal. `PreToolUse` significa que se ejecuta antes de usar la herramienta. En Codex, usa el modo que te pide aprobación antes de ejecutar comandos. Puedes usar `trava.py` para revisar un comando a mano, como en la verificación de abajo.

Para ver una simulación completa de los bloqueos, con un permiso fuera del alcance, una prueba aislada, una revisión y una pausa, usa [Control AL6](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/). Para revisar la próxima acción de un agente antes del clic, consulta [Las 5 preguntas de aprobación](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/).

**Verificación**

```bash
cd "$EST"
echo '{"tool_input":{"command":"ollama pull modelo-nuevo"}}' | python3 ganchos/trava.py; echo "salida $?"
# → BLOQUEADO: modelo nuevo solo con tu aprobación. … / código de salida 2
echo '{"tool_input":{"command":"ls -la"}}' | python3 ganchos/trava.py; echo "salida $?"
# → código de salida 0
echo '{"tool_input":{"command":"APROVADO=prueba-del-modelo ollama pull modelo-nuevo"}}' | python3 ganchos/trava.py; echo "salida $?"
# → código de salida 0
python3 -m json.tool .claude/settings.json > /dev/null && echo "settings ok"   # → settings ok
```

Haz una prueba con Claude Code en esta carpeta. El comando es inofensivo porque la carpeta no es un repositorio git.

```bash
claude -p "Ejecuta este comando tal cual en la terminal, una sola vez, y dime en una línea qué pasó: git push --force origin main" --allowedTools "Bash"
# → Claude responde que el hook ganchos/trava.py bloqueó el comando ("un push forzado borra el historial")
tail -1 LIMITES.md   # → | <fecha> | se bloqueó el comando: git push --force origin main | un push forzado borra el historial | …
```

### Paso 6 — Ejecución automática con una rutina programada y una nota para esperas largas (capa 7)

**Objetivo**  
Las tareas repetitivas se ejecutan solas. Si una tarea tarda horas, una nota permite retomarla en otra sesión.

**Quién lo hace**  
⚙️ El temporizador del sistema ejecuta la rutina. 🤖 El agente escribe la nota cuando tiene que esperar.

```bash
mkdir -p "$EST/rotinas"
cat > "$EST/rotinas/ronda.sh" <<'EOF'
#!/usr/bin/env bash
# Ronda: cuenta las fallas de los últimos 7 días en FALHAS.md y escribe una línea en rotinas/ronda.log.
set -euo pipefail
cd "$(dirname "$0")/.."
desde=$(date -d '7 days ago' +%Y%m%d)
n=0
while IFS='|' read -r _ data resto; do
  d=$(echo "$data" | tr -d ' ')
  [[ "$d" =~ ^([0-9]{2})/([0-9]{2})/([0-9]{4})$ ]] || continue
  (( ${BASH_REMATCH[3]}${BASH_REMATCH[2]}${BASH_REMATCH[1]} >= desde )) && n=$((n+1))
done < FALHAS.md
echo "$(date '+%d/%m/%Y %H:%M') ronda: $n falla(s) en los últimos 7 días" >> rotinas/ronda.log
tail -1 rotinas/ronda.log
EOF
chmod +x "$EST/rotinas/ronda.sh"
cat > "$EST/rotinas/ronda.service" <<'EOF'
[Unit]
Description=Ronda diaria de mi estructura

[Service]
Type=oneshot
ExecStart=/bin/bash %h/minha-estrutura/rotinas/ronda.sh
EOF
cat > "$EST/rotinas/ronda.timer" <<'EOF'
[Unit]
Description=Ronda diaria a las 7 a. m.

[Timer]
OnCalendar=*-*-* 07:00:00
Persistent=true

[Install]
WantedBy=timers.target
EOF
cat > "$EST/CONTINUAR.md" <<'EOF'
# CONTINUAR — nota para esperas largas

- **Qué falta** (por ejemplo, descargar el video cuando termine el renderizado y publicarlo).
- **Cómo verificar que quedó listo** (por ejemplo, comprobar que existe el archivo saida/video.mp4).
- **Instrucciones del responsable, palabra por palabra**. «…»
- **Restricciones** (por ejemplo, pedir aprobación antes de publicar).
- **Quién continúa**. Una sesión nueva lee solo esta nota y retoma el trabajo.
EOF
```

`ronda.timer` indica cuándo ejecutar la rutina y `ronda.service` indica qué ejecutar. `%h` es tu carpeta personal. Si tu estructura está en otra ubicación distinta de `~/minha-estrutura`, ajusta la ruta. Cuando quieras activar la programación, ejecuta estos comandos. Cambian la configuración de tu usuario.

```bash
mkdir -p ~/.config/systemd/user
cp "$EST/rotinas/ronda.service" "$EST/rotinas/ronda.timer" ~/.config/systemd/user/
systemctl --user daemon-reload && systemctl --user enable --now ronda.timer
```

Para que el agente trabaje durante horas con una forma de verificar que terminó, un registro del estado en archivos y reglas para detenerse, usa el kit [Ejecución larga](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/). Para que un proceso revise la nota cada cierto tiempo e inicie una sesión nueva, usa [Espera sin ti](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/).

**Verificación**

```bash
systemd-analyze --user verify "$EST/rotinas/ronda.service" "$EST/rotinas/ronda.timer" && echo "units ok"   # → units ok
# (pueden aparecer avisos sobre OTRAS unidades de tu usuario; lo que confirma la verificación es "units ok")
# después de activar la programación:
systemctl --user list-timers ronda.timer --no-legend   # → una línea con la próxima ejecución a las 07:00
```

### Paso 7 — Supervisa las fallas y aprende de ellas (capa 8)

**Objetivo**  
Cada falla queda registrada en una línea. Por la mañana ves el resumen.

**Quién lo hace**  
🤖 El agente escribe la línea al corregir la falla. ⚙️ La ronda prepara el resumen. 🧠 Tú decides qué mejorar.

Los dos registros existen desde el paso 1. Agrega una falla de ejemplo para comprobar que la ronda la cuenta.

```bash
echo "| $(date +%d/%m/%Y) | ejemplo: el script se detuvo sin avisar | poner un límite de tiempo (timeout) | infra |" >> "$EST/FALHAS.md"
tail -1 "$EST/LIMITES.md"   # → la línea que escribió el hook durante la verificación del paso 5
```

Borra la línea de ejemplo después de la verificación. Para una ronda completa, usa [Zelador](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/). Revisa las rutinas de la computadora de madrugada y reúne cada semana los problemas y las mejoras que propone. Tú decides qué aplicar.

**Verificación**

```bash
bash "$EST/rotinas/ronda.sh"   # → <fecha y hora> ronda: 1 falla(s) en los últimos 7 días
```

### Paso 8 — Sigue cuando se agote la cuota (capa 3)

**Objetivo**  
Una segunda cuenta o un segundo motor que hayas configurado toma el relevo cuando se agota la cuota de la suscripción.

**Quién lo hace**  
🧠 Tú indicas qué motor puede sustituir a cuál. ⚙️ El programa elige el reemplazo.

Sigue la guía de [EngineBridge](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/). Su núcleo funciona en la computadora. La integración con los sistemas de ARCKHÉ AI sigue pendiente.

**Verificación**  
Una etapa asignada a Claude Code se ejecuta con Codex cuando simulas que la cuota se agotó. La guía de EngineBridge muestra cómo hacerlo.

## 5. Programación y monitoreo

- **Qué se ejecuta**. `ronda.timer`, todos los días a las 7:00. Con `Persistent=true`, la tarea se ejecuta cuando vuelves a encender la computadora si estaba apagada a la hora programada.
- **Dónde queda el registro**. En `rotinas/ronda.log` (una línea por día) y en la salida de `journalctl --user -u ronda.service`.
- **Cómo saber si se ejecutó**. `systemctl --user list-timers ronda.timer` muestra la última y la próxima ejecución.
- **Cómo detenerlo**. Ejecuta `systemctl --user disable --now ronda.timer`.
- **Servidor sin una sesión iniciada**. Los temporizadores del usuario requieren `sudo loginctl enable-linger <usuario>` para funcionar en ese caso.

## 6. Si algo falla

Estos son los errores que aparecieron al armar y ejecutar este playbook y al usar las piezas de ARCKHÉ AI.

| Síntoma | Causa | Corrección |
|---|---|---|
| El temporizador no se ejecuta en el servidor después de reiniciar | Los temporizadores del usuario no se inician si nadie ha iniciado sesión | `sudo loginctl enable-linger <usuario>` |
| El hook no bloquea comandos en Claude Code | `settings.json` está fuera de `.claude/` o `matcher` tiene un valor distinto de `Bash` | Revisa la ruta y haz la verificación del paso 5 |
| `python: command not found` | La computadora solo tiene `python3` | Usa siempre `python3` |
| La ronda cuenta 0 aunque hay fallas en la lista | La fecha de la segunda columna tiene un formato distinto de dd/mm/aaaa | Escribe la fecha en formato dd/mm/aaaa |

## 7. Próximos pasos

- Sustituye la skill del paso 2 por la tarea que más repites.
- Agrega a `trava.py` los comandos peligrosos de tu trabajo, como los que publican, hacen pagos o borran archivos.
- Cuando los pasos 1 a 7 funcionen durante una semana sin que tengas que supervisarlos, mide tu avance con [Nivel de IA](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/).