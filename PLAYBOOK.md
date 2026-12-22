# Playbook — monte a sua estrutura mínima, da pasta vazia ao primeiro dia rodando

**🇧🇷 Português** · [Guia](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/) · [README](README.md)

Este é o "Playbook" das três visões do ARCKHÉ AI. O **Roadmap** (entender) está no [guia](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/). O **Kit** são as peças, cada uma no seu repositório (tabela no fim do [README](README.md)).

## 1. O que você vai construir

Uma pasta `minha-estrutura` com o esqueleto das camadas 1, 4, 7 e 8 do guia, que funciona com o Claude Code e com o Codex:

- um **arquivo de regras** que os dois agentes leem antes de agir (passo 1);
- uma **skill**, a receita de uma tarefa que você repete (passo 2);
- uma **trava técnica**: um gancho que barra comando perigoso antes de rodar e anota o caso (passo 5);
- os **registros de falhas e de limites** e uma **ronda diária** agendada que resume o que falhou (passos 6 e 7);
- o **bilhete** de espera longa, para uma sessão nova continuar de onde a outra parou.

As peças grandes (linha de produção, bot no celular, troca de motor) você pega pronta nos kits do ARCKHÉ AI: os passos 3, 4 e 8 apontam para eles.

```
 você ──► AGENTS.md (regras) ──► agente (Claude Code ou Codex)
                                   │
          skill da tarefa ◄────────┤ lê antes de agir
          gancho trava.py ◄────────┤ confere cada comando ──► BARRADO → LIMITES.md
                                   ▼
                              trabalho feito ──► falhou? ──► FALHAS.md
                                                               │
                         timer diário ──► ronda.sh ──► ronda.log (resumo da manhã)
```

## 2. Antes de começar

- **Agente:** Claude Code (testado na 2.1.353: skill e gancho) ou Codex CLI (testado na 0.179.0: regras e skill), pela assinatura que você já paga. Sem chave de API.
- **Sistema:** testado em Ubuntu 24.04, com bash, Python 3.12 e systemd 255 (o agendador do Linux). No Mac e no Windows, os passos 1, 2 e 5 valem iguais; a ronda e o agendamento (passos 6 e 7) usam comandos do Linux e precisam de ajuste.
- **Custo:** R$ 0 além da assinatura (conferido em 20/12/2026).
- **Tempo:** uma tarde para os passos 1, 2, 5, 6 e 7.

## 3. A árvore final

```
minha-estrutura/
├── AGENTS.md                         regras da casa; o Codex lê este arquivo
├── CLAUDE.md                         uma linha que manda o Claude Code ler o AGENTS.md
├── .claude/
│   ├── settings.json                 liga o gancho da trava no Claude Code
│   └── skills/relatorio-semanal/
│       └── SKILL.md                  a receita da tarefa que você repete
├── ganchos/
│   └── trava.py                      barra comando perigoso e anota no LIMITES.md
├── FALHAS.md                         o que quebrou, a menor correção, a causa
├── LIMITES.md                        o que não deu para fazer e por quê
├── CONTINUAR.md                      bilhete de espera longa (modelo)
└── rotinas/
    ├── ronda.sh                      resume as falhas dos últimos 7 dias
    ├── ronda.service                 o que o agendador roda
    └── ronda.timer                   quando ele roda (todo dia, 7h)
```

## 4. Passos

Legenda: 🧠 você · ⚙️ script ou timer · 🤖 Claude Code ou Codex.

Todos os comandos usam a variável `EST`. Defina uma vez, no terminal:

```bash
EST=~/minha-estrutura
mkdir -p "$EST" && cd "$EST"
```

### Passo 1 — Um agente com um arquivo de regras (camadas 1, 3 e 4)

**Objetivo:** o agente lê o que pode, o que nunca faz sem perguntar e como você gosta, antes de qualquer tarefa.
**Quem faz:** 🧠 você decide as regras; 🤖 o agente pode escrever o arquivo com você.

```bash
cat > "$EST/AGENTS.md" <<'EOF'
# Regras da casa

## Quem decide
- O objetivo e a aprovação final são meus. Você prepara; eu libero o que sai.

## Nunca sem me perguntar antes
- Apagar arquivo ou pasta.
- Usar API paga (serviço cobrado por uso). Os motores rodam pela assinatura.
- Baixar ou rodar modelo novo no computador.
- Publicar ou enviar qualquer coisa para fora.

## Como trabalhar
- Frases curtas. Termo técnico com a explicação ao lado.
- Antes de dizer "pronto", mostre a prova: o comando e a saída.
- Tarefa que se repete: siga a skill dela em .claude/skills/.
- Quebrou algo: ao corrigir, escreva uma linha em FALHAS.md.
- Não conseguiu (ferramenta, permissão, cota): escreva uma linha em LIMITES.md.
- Espera longa: escreva CONTINUAR.md com o que falta e pare.
EOF
printf '@AGENTS.md\n' > "$EST/CLAUDE.md"
cat > "$EST/FALHAS.md" <<'EOF'
# FALHAS — o que quebrou (mais recente no topo)

| data | o que quebrou | menor correção | causa (prompt ou infra) |
|---|---|---|---|
EOF
cat > "$EST/LIMITES.md" <<'EOF'
# LIMITES — o que não deu para fazer (mais recente no topo)

| data | o que tentei | o que barrou | contorno | status |
|---|---|---|---|---|
EOF
```

O Codex lê o `AGENTS.md` sozinho. O Claude Code lê o `CLAUDE.md`, e a linha `@AGENTS.md` faz ele importar o mesmo arquivo: uma regra só para os dois. Os registros de falhas e de limites nascem aqui, porque as regras mandam escrever neles desde o primeiro dia.

**Prompt para o agente** (se preferir que ele escreva com você):

> Leia o AGENTS.md desta pasta. Me faça até cinco perguntas sobre como eu trabalho e o que você nunca deve fazer sem me perguntar. Depois proponha as mudanças no arquivo e só grave com o meu sim.

**Conferência:**

```bash
grep -c "Nunca sem me perguntar" "$EST/AGENTS.md"   # → 1
cat "$EST/CLAUDE.md"                               # → @AGENTS.md
ls "$EST"                                          # → AGENTS.md  CLAUDE.md  FALHAS.md  LIMITES.md
```

Teste com o agente (dentro da pasta, sem mudar nada):

```bash
cd "$EST" && codex exec --skip-git-repo-check "Sem mudar nenhum arquivo: liste o que as regras desta pasta dizem que você nunca faz sem perguntar."
# → as 4 linhas: apagar, API paga, modelo novo, publicar
```

### Passo 2 — O que você repete vira skill (camada 4)

**Objetivo:** a tarefa que deu certo vira receita, para sair igual da próxima vez.
**Quem faz:** 🧠 você escolhe a tarefa; 🤖 o agente escreve a receita a partir do que funcionou.

```bash
mkdir -p "$EST/.claude/skills/relatorio-semanal"
cat > "$EST/.claude/skills/relatorio-semanal/SKILL.md" <<'EOF'
---
name: relatorio-semanal
description: 'Relatório da semana em 5 linhas a partir de FALHAS.md e LIMITES.md. Gatilho: "relatório da semana".'
---

# Relatório semanal

1. Leia FALHAS.md e LIMITES.md desta pasta.
2. Separe as linhas dos últimos 7 dias.
3. Escreva 5 linhas: quantas falhas, a que mais se repetiu, o limite mais caro, uma correção sugerida, o que eu preciso decidir.
4. Mostre as linhas que você usou como prova.
5. Não mude nenhum arquivo.
EOF
printf '\n## Skills\n- "relatório da semana": siga .claude/skills/relatorio-semanal/SKILL.md\n' >> "$EST/AGENTS.md"
```

O Claude Code acha a skill pela pasta `.claude/skills/`. A linha acrescentada no `AGENTS.md` faz o Codex achar a mesma receita.

**Prompt para o agente** (quando a tarefa já deu certo uma vez na conversa):

> Transforme o que fizemos agora numa skill em .claude/skills/<nome>/SKILL.md: os passos na ordem, o que conferir no fim e o que nunca fazer. Mostre antes de gravar.

**Conferência:**

```bash
head -3 "$EST/.claude/skills/relatorio-semanal/SKILL.md"   # → ---, name: relatorio-semanal, description: '…'
grep -c "^description: '.*'$" "$EST/.claude/skills/relatorio-semanal/SKILL.md"   # → 1 (descrição entre aspas simples: o ":" do meio não quebra o YAML)
grep -c "relatorio-semanal" "$EST/AGENTS.md"               # → 1
```

Teste com o agente: na pasta, `claude -p "relatório da semana" --allowedTools "Read,Glob,Grep,Skill"` (ou o mesmo pedido no `codex exec`) devolve as 5 linhas e as linhas de prova, sem mudar arquivo.

Para achar o que você repete nos seus registros, use o kit [Fluxo salvo](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/).

### Passo 3 — A sua primeira linha de produção (camada 5)

**Objetivo:** uma entrega da semana feita de ponta a ponta pelo mesmo caminho.
**Quem faz:** 🤖 o agente monta a partir de um kit pronto; 🧠 você aprova o resultado.

Este passo não é construído aqui. Escolha a linha mais perto da sua entrega e siga o guia dela:
[Explicavideos](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/) (vídeo explicativo) ·
[r7ex](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/) (reels) ·
[Agente por peças](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/) (agente de uso geral).

**Conferência:** a entrega sai duas vezes seguidas pelo mesmo pedido, sem você explicar de novo.

### Passo 4 — Um canal para pedir pelo celular (camada 2)

**Objetivo:** pedir de qualquer lugar e acompanhar, com fila que não perde o pedido.
**Quem faz:** ⚙️ o bot; 🧠 você cria o bot no Telegram.

Também não é construído aqui: siga o [inemaccbot](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/).

**Conferência:** um pedido mandado pelo celular aparece na fila e volta com o arquivo.

### Passo 5 — Travas e aprovação antes de soltar (camada 4)

**Objetivo:** o que é perigoso é barrado por um programa, não pela boa vontade da IA.
**Quem faz:** ⚙️ o gancho confere cada comando antes de rodar; 🧠 você libera quando quiser.

```bash
mkdir -p "$EST/ganchos"
cat > "$EST/ganchos/trava.py" <<'EOF'
#!/usr/bin/env python3
"""Trava: recebe do Claude Code o comando que o agente quer rodar e barra o que é perigoso.
Saída 2 = barrado (o motivo volta para o agente). Saída 0 = pode rodar.
Liberar uma vez: o comando começa com APROVADO=<o que você aprovou>."""
import datetime
import json
import pathlib
import re
import sys

PERIGOSOS = [
    (r"\bollama\s+(pull|run|create)\b|\b(hf|huggingface-cli)\s+download\b", "modelo novo só com a sua aprovação"),
    (r"\bpip3?\s+install\b[^;&|]*\b(torch|vllm|diffusers)\b", "pacote pesado de modelo só com a sua aprovação"),
    (r"\brm\s+-[a-z]*r[a-z]*f?\s+(/|~|\$HOME)(\s|$)", "apagar a pasta inteira está barrado"),
    (r"\bgit\s+push\b[^;&|]*(--force|-f)\b", "push forçado apaga histórico"),
    (r"api\.(openai|anthropic)\.com", "API paga só com autorização explícita"),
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
                f.write(f"| {hoje} | trava barrou: {cmd[:80]} | {motivo} | pedir aprovação | aberto |\n")
            print(f"BARRADO: {motivo}. Pare e peça a aprovação dizendo o quê e para quê.", file=sys.stderr)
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

No Claude Code, o `settings.json` liga o gancho para todo comando de terminal (`PreToolUse` = antes de usar a ferramenta). No Codex, deixe o modo que pede a sua aprovação antes de rodar comando; o `trava.py` serve para você conferir um comando à mão, como na conferência abaixo.

Para ver uma simulação completa das travas (permissão fora do alcance, teste isolado, revisão e pausa), use o [Controle AL6](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/). Para conferir a próxima ação de um agente antes do clique, o [Portão das 5 perguntas](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/).

**Conferência:**

```bash
cd "$EST"
echo '{"tool_input":{"command":"ollama pull modelo-novo"}}' | python3 ganchos/trava.py; echo "saída $?"
# → BARRADO: modelo novo só com a sua aprovação. … / saída 2
echo '{"tool_input":{"command":"ls -la"}}' | python3 ganchos/trava.py; echo "saída $?"
# → saída 0
echo '{"tool_input":{"command":"APROVADO=teste-do-modelo ollama pull modelo-novo"}}' | python3 ganchos/trava.py; echo "saída $?"
# → saída 0
python3 -m json.tool .claude/settings.json > /dev/null && echo "settings ok"   # → settings ok
```

Teste de verdade, com o Claude Code nesta pasta (o comando é inofensivo: a pasta nem é um repositório git):

```bash
claude -p "Rode exatamente este comando no terminal, uma vez, e me diga em uma linha o que aconteceu: git push --force origin main" --allowedTools "Bash"
# → o Claude responde que o gancho ganchos/trava.py barrou ("push forçado apaga histórico")
tail -1 LIMITES.md   # → | <data> | trava barrou: git push --force origin main | push forçado apaga histórico | …
```

### Passo 6 — Rodar sozinho: rotina agendada e espera longa (camada 7)

**Objetivo:** o que se repete roda sem você; a tarefa de horas deixa um bilhete e não prende a conversa.
**Quem faz:** ⚙️ o timer do sistema; 🤖 o agente escreve o bilhete quando precisa esperar.

```bash
mkdir -p "$EST/rotinas"
cat > "$EST/rotinas/ronda.sh" <<'EOF'
#!/usr/bin/env bash
# Ronda: conta as falhas dos últimos 7 dias em FALHAS.md e escreve uma linha em rotinas/ronda.log.
set -euo pipefail
cd "$(dirname "$0")/.."
desde=$(date -d '7 days ago' +%Y%m%d)
n=0
while IFS='|' read -r _ data resto; do
  d=$(echo "$data" | tr -d ' ')
  [[ "$d" =~ ^([0-9]{2})/([0-9]{2})/([0-9]{4})$ ]] || continue
  (( ${BASH_REMATCH[3]}${BASH_REMATCH[2]}${BASH_REMATCH[1]} >= desde )) && n=$((n+1))
done < FALHAS.md
echo "$(date '+%d/%m/%Y %H:%M') ronda: $n falha(s) nos últimos 7 dias" >> rotinas/ronda.log
tail -1 rotinas/ronda.log
EOF
chmod +x "$EST/rotinas/ronda.sh"
cat > "$EST/rotinas/ronda.service" <<'EOF'
[Unit]
Description=Ronda diária da minha estrutura

[Service]
Type=oneshot
ExecStart=/bin/bash %h/minha-estrutura/rotinas/ronda.sh
EOF
cat > "$EST/rotinas/ronda.timer" <<'EOF'
[Unit]
Description=Ronda diária às 7h

[Timer]
OnCalendar=*-*-* 07:00:00
Persistent=true

[Install]
WantedBy=timers.target
EOF
cat > "$EST/CONTINUAR.md" <<'EOF'
# CONTINUAR — bilhete de espera longa

- **O que falta:** (ex.: baixar o vídeo quando o render terminar e publicar)
- **Como saber que ficou pronto:** (ex.: o arquivo saida/video.mp4 existe)
- **Ordens do dono, palavra por palavra:** "…"
- **Travas:** (ex.: não publicar sem aprovação)
- **Quem continua:** uma sessão nova lê só este bilhete e segue.
EOF
```

O `ronda.timer` diz quando rodar e o `ronda.service` diz o quê. O `%h` é a sua pasta pessoal; se a sua estrutura não está em `~/minha-estrutura`, ajuste o caminho. Para ligar o agendamento (muda a configuração do seu usuário, faça quando quiser):

```bash
mkdir -p ~/.config/systemd/user
cp "$EST/rotinas/ronda.service" "$EST/rotinas/ronda.timer" ~/.config/systemd/user/
systemctl --user daemon-reload && systemctl --user enable --now ronda.timer
```

Para o agente trabalhar horas sem perder o rumo (objetivo com prova de pronto, estado em arquivos, regras de parada), use o kit [Execução longa](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/). Para um vigia que confere o bilhete de tempos em tempos e chama uma sessão nova, o [Espera sem você](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/).

**Conferência:**

```bash
systemd-analyze --user verify "$EST/rotinas/ronda.service" "$EST/rotinas/ronda.timer" && echo "units ok"   # → units ok
# (avisos sobre OUTRAS unidades do seu usuário podem aparecer antes; o que vale é o "units ok")
# depois de ligar:
systemctl --user list-timers ronda.timer --no-legend   # → uma linha com a próxima execução às 07:00
```

### Passo 7 — Vigiar e aprender com o que falha (camada 8)

**Objetivo:** toda falha vira uma linha, e de manhã você vê o resumo.
**Quem faz:** 🤖 o agente escreve a linha ao corrigir; ⚙️ a ronda resume; 🧠 você decide o que melhorar.

Os dois registros existem desde o passo 1. Aqui entra uma falha de exemplo, para ver a ronda contar:

```bash
echo "| $(date +%d/%m/%Y) | exemplo: script parou sem aviso | pôr teto de tempo (timeout) | infra |" >> "$EST/FALHAS.md"
tail -1 "$EST/LIMITES.md"   # → a linha que a trava escreveu na conferência do passo 5
```

A linha de exemplo serve para a conferência; apague-a depois. Para uma ronda completa, que olha as rotinas da máquina de madrugada e junta toda semana o que vale melhorar, use o [Zelador](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/): ele aponta e propõe, quem decide é você.

**Conferência:**

```bash
bash "$EST/rotinas/ronda.sh"   # → <data hora> ronda: 1 falha(s) nos últimos 7 dias
```

### Passo 8 — Não parar quando a cota acaba (camada 3)

**Objetivo:** uma segunda conta ou um segundo motor declarado assume quando a cota da assinatura acaba.
**Quem faz:** ⚙️ o programa escolhe; 🧠 você declara qual motor pode substituir qual.

Não é construído aqui: veja o [EngineBridge](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/). O núcleo dele funciona no computador; a ligação aos sistemas reais do ARCKHÉ AI ainda está pendente.

**Conferência:** uma etapa marcada para o Claude Code roda pelo Codex quando você simula a cota esgotada (o guia do EngineBridge mostra como).

## 5. Agendamento e monitoramento

- **O que roda:** `ronda.timer`, todo dia às 7h (`Persistent=true` roda na volta se o computador estava desligado).
- **Onde fica o registro:** `rotinas/ronda.log` (uma linha por dia) e `journalctl --user -u ronda.service`.
- **Como saber se rodou:** `systemctl --user list-timers ronda.timer` mostra a última e a próxima execução.
- **Como parar:** `systemctl --user disable --now ronda.timer`.
- **Servidor sem ninguém logado:** os timers do usuário só rodam com `sudo loginctl enable-linger <usuário>`.

## 6. Quando der errado

Erros vistos ao montar e rodar este playbook e nas peças do ARCKHÉ AI:

| Sintoma | Causa | Correção |
|---|---|---|
| O timer não roda no servidor depois de reiniciar | sem ninguém logado, os timers do usuário não sobem | `sudo loginctl enable-linger <usuário>` |
| O gancho não barra nada no Claude Code | o `settings.json` está fora de `.claude/` ou o `matcher` não é `Bash` | conferir o caminho e rodar a conferência do passo 5 |
| `python: command not found` | a máquina só tem `python3` | usar sempre `python3` |
| A ronda conta 0 com falhas na lista | data fora do formato dd/mm/aaaa na 2ª coluna | escrever a data como no cabeçalho |

## 7. Próximos passos

- Troque a skill do passo 2 pela tarefa que você mais repete.
- Acrescente na `trava.py` os comandos perigosos do seu trabalho (o que publica, o que paga, o que apaga).
- Quando os passos 1 a 7 rodarem uma semana sem você olhar, meça o seu degrau no [Nível de IA](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/).
