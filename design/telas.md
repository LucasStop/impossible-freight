# Inventário de telas: Transportadora Impossível

Fluxo e regras em [README.md](README.md). Tela só vai para desenvolvimento com status `aprovada`, e nenhuma tela é prototipada antes da B00 (identidade visual) estar `aprovada`.

| ID | Tela / fluxo | História (PRD) | Estados prototipados | Protótipo | Status | Aprovada em | Notas |
|---|---|---|---|---|---|---|---|
| B00 | Identidade visual: logo ou ícone, paleta e tipografia (`DESIGN.md` §1 e `brand/`) | todas | n/a | brand/ | aprovada | 2026-12-25 | Aprovar antes da primeira tela |
| T01 | Menu inicial | US-05, US-21 | a fazer: padrão, com empresa salva | | rascunho | | |
| T02 | Mapa de rotas e dificuldade | US-11, US-15, US-18 | a fazer: rota bloqueada, aberta, entregue | | rascunho | | |
| T03 | Criar e entrar em sala | US-06 | a fazer: padrão, carregando, erro, sala cheia | | rascunho | | |
| T04 | Escolha de sócio e postos | US-03, US-12 | a fazer: sozinho, com 2, 3 e 4 pessoas, sócio ocupado | | rascunho | | |
| T05 | HUD da viagem | US-01, US-02, US-03, US-04 | a fazer: cada posto, volume no chão, desafio, no chão a pé | | rascunho | | |
| T06 | Entrega | US-09 | a fazer: tudo inteiro, com perda, sem carga | | rascunho | | |
| T07 | Oficina | US-09, US-10, US-20 | a fazer: peças, ajudantes, enfeites, sem dinheiro | | rascunho | | |
| T08 | Cena da história | US-19 | a fazer: sozinho, esperando o grupo pular | | rascunho | | |
| T09 | Opções | US-14 | a fazer: padrão, ouvindo tecla, conflito | | rascunho | | |
| T10 | Pausa | US-06, US-21 | a fazer: sozinho, online | | rascunho | | |
| T11 | Fale com a gente | US-21 | a fazer: padrão, navegador não abriu | | rascunho | | |
| T12 | Avisos de conexão | US-06 | a fazer: convidado saiu, viagem acabou | | rascunho | | |

Estados: padrão, vazio, carregando, erro (marcar os que se aplicam e foram prototipados).
Status: rascunho, em revisão, aprovada, implementada.

## Fluxos

| Fluxo | Telas | Protótipo navegável | Status |
|---|---|---|---|
| Jogar sozinho | T01, T02, T04, T08, T05, T06, T07 | | rascunho |
| Jogar com amigos | T01, T03, T02, T04, T08, T05, T06, T07, T12 | | rascunho |
