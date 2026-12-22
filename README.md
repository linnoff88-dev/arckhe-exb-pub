# Estrutura ARCKHÉ AI — a IA que trabalha todo dia, vista por dentro

[![Estrutura ARCKHÉ AI: por dentro da estrutura](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

Esta é a visão geral da estrutura de IA que o ARCKHÉ AI usa todos os dias, no formato de apresentação: nove camadas (de quem decide até a máquina), o caminho de um pedido do celular até a publicação, as oito regras que seguram tudo e os degraus de autonomia AL3 a AL6. Serve para quem já usa o Claude Code ou o Codex, ou quer começar, e quer montar a própria estrutura de agentes. Entrega a ordem para montar a sua, em oito passos, com um guia aberto em cada passo. É só ler; para montar, basta o agente da sua assinatura.

**Pedido para colar na sua IA (Claude Code ou Codex):**

> Leia o guia https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ e o repositório https://github.com/linnoff88-dev/arckhe-exb-pub (README e PLAYBOOK). Me faça até cinco perguntas sobre como eu uso IA hoje. Depois me diga em qual degrau (AL1 a AL6) eu estou e por qual dos oito passos eu devo começar, e abra o guia desse passo. Não instale nem mude nada antes do meu sim.

## 📖 Guia de uso

Guia completo (landing + visão geral + a ordem de montar): **https://linnoff88-dev.github.io/arckhe-exb-pub/guia/**

## As três visões

| Visão | Onde | O que traz |
|---|---|---|
| **Roadmap** (entender) | [o guia](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/) | camadas, caminho de um pedido, regras, degraus, os 8 passos |
| **Playbook** (construir do zero) | [PLAYBOOK.md](PLAYBOOK.md) | da pasta vazia à estrutura mínima: regras, skill, trava, registros, ronda agendada |
| **Kit** (as peças prontas) | a tabela abaixo | cada peça tem o seu repositório e o seu guia |

### As peças e o guia aberto de cada uma

| Passo | Peça | Camada | Guia |
|---|---|---|---|
| 1 | Agente por peças | Motores, Regras | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| 2 | Fluxo salvo (skills) | Regras e saber | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| 3 | Explicavideos · r7ex · rtex | Linhas de produção | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ · https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ · https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| 4 | inemaccbot · Jarvis (openpcbotv3) | Canais | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ · https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| 5 | Controle AL6 · Portão das 5 perguntas | Regras e saber | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ · https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| 6 | Execução longa · Espera sem você (Vigia) | Operação contínua | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ · https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| 7 | Zelador (aponta e propõe; você decide) | Memória e aprendizado | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| 8 | EngineBridge (núcleo pronto; ligação aos sistemas pendente) | Motores | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| — | ARCKHÉ AI Design · yt-pubx | Regras · Publicação | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ · https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |
| antes e depois | Nível de IA · Visão AL6 | medir o degrau | https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ · https://linnoff88-dev.github.io/arckhe-exb-pub/guia/ |

**Aplicado a negócios:** a mesma estrutura em sete negócios, com o Comércio testado de ponta a ponta: [Estrutura ARCKHÉ AI nos negócios](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/).

**Onde baixar?** Não há instalador: a estrutura é feita de peças, cada uma no seu repositório. Este repositório é https://github.com/linnoff88-dev/arckhe-exb-pub e traz o mapa (o guia) e o playbook.

---

## Instalação técnica

Não há nada para instalar neste repositório: o guia é uma página estática.

- **Ver o guia no seu computador:** abra `guia/index.html` no navegador (ou `python3 -m http.server` na raiz e acesse `http://localhost:8000/guia/`).
- **Montar a sua estrutura mínima:** siga o [PLAYBOOK.md](PLAYBOOK.md). Testado em Ubuntu 24.04, Python 3.12, systemd 255, Claude Code 2.1.353 e Codex CLI 0.179.0, em 20/12/2026. O gancho da trava foi conferido de verdade no Claude Code (barrou `git push --force` e anotou no `LIMITES.md`).

### Arquivos

| Arquivo | Para que serve |
|---|---|
| `guia/index.html`, `guia/en/`, `guia/es/` | o guia em PT, EN e ES (página única, sem build) |
| `guia/assets/` | banners (um por idioma), foto da hero, fotos dos perfis e das questões |
| `capa/capa.png` | capa do catálogo (portal) |
| `PLAYBOOK.md` | construção da estrutura mínima, da pasta vazia ao primeiro dia rodando |
| `README.md`, `README.en.md`, `README.es.md` | este texto nos três idiomas |

### Como os números do guia foram contados (20/12/2026)

Os números da seção "Medido" são da estrutura do ARCKHÉ AI, contados na máquina dela. Para recontar, na mesma máquina:

| Número | Comando |
|---|---|
| 1.385 projetos no índice | `sed -n 3p ~/projetos/wifi/projetos.md` (o cabeçalho do índice diário traz o total) |
| 515 com link de guia público | `grep -c 'github.io/.*/guia' ~/projetos/wifi/projetos.md` (conta linhas com link de guia, não guias conferidos no ar) |
| 119 rotinas agendadas | `systemctl --user list-timers --all --no-legend \| wc -l` |
| 73 skills ativas + 83 na reserva | `ls -d ~/.claude/skills/*/ \| wc -l` e `ls -d ~/projetos/skills-reserva/.claude/skills/*/ \| wc -l` |
| 208 vídeos em 30 dias (198 públicos, 10 agendados), 16 canais | linhas de `~/.local/share/yt-pubx/historico.jsonl` com `data` de 20/11 a 20/12/2026; contar `privacy.privacyStatus` e `canal` distintos |
| 11% → 61% em 90 dias | exemplo de medição do kit [Nível de IA](https://linnoff88-dev.github.io/arckhe-exb-pub/guia/) (novembro de 2026) |

## O processo, do início ao fim

Como este guia é feito e atualizado. Legenda: 🧠 sessão com o Nei · ⚙️ script · 🤖 agente (`claude -p` ou subagente).

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Gravar o foco (pedido, promessa, público, travas) | `~/projetos/output/exb-pub-guia/FOCO.md` | 🧠 |
| 2 | Recontar os números | os comandos da tabela acima | ⚙️ |
| 3 | Gerar capa, banners (PT/EN/ES) e fotos pelo Codex da assinatura | `gerar-capa.cjs --gerador auto`, `gerar-banner.sh`, `gerar-foto.sh` (skill `projetos-landing-guia`) | ⚙️ |
| 4 | Escrever o corpo em PT | `~/projetos/output/exb-pub-guia/corpo.pt.html` | 🤖 + 🧠 |
| 5 | Montar e traduzir | `python3 ~/.claude/skills/projetos-landing-guia/assets/novo-guia.py exb-pub --monta` e `--idiomas` (tradução pelo `arckhe-traduz`) | ⚙️ |
| 6 | Conferir o padrão | `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py ~/projetos/exb-pub` até "PRONTO" + prints de 1366 e 420 px | ⚙️ |
| 7 | Revisão independente | agente novo, que não escreveu a página | 🤖 |
| 8 | Publicar | commit + push; GitHub Pages serve `https://linnoff88-dev.github.io/arckhe-exb-pub/guia/` | 🧠 |

## Licença

MIT.
