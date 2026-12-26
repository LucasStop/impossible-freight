# Arquitetura: Transportadora Impossível

Visão das partes do sistema e de como se conectam. Cada parte aqui ganha uma linha em [TESTING.md](TESTING.md). Decisões difíceis de reverter viram ADR em [adr/](adr/). Telas em [../design/telas.md](../design/telas.md).

Status: aprovado em 2026-12-26 (Lucas).

## 1. Contexto
- **O que o sistema faz:** jogo cooperativo de travessia para computador. Sozinho, roda sem internet. Online, uma pessoa hospeda e até três entram. Regras no [GDD](GDD.md).
- **Quem usa e quem integra:** jogadores; Epic Online Services (EOS) para salas; um formulário externo para suporte; loja de jogos.
- **Restrições:** orçamento zero até a Steam, uma pessoa desenvolvendo, repositório público, Mac, Windows e Linux.

## 2. Partes do sistema

| Parte | Responsabilidade | Tecnologia | Pasta | Depende de | Dado sensível? |
|---|---|---|---|---|---|
| Regras | Tiro, carroça, tranco, carga, postos, ajudantes, desafios, dinheiro | GDScript puro, sem nó de cena | `core/` | nada | não |
| Dados | Rotas, cargas, desafios, preços, dificuldades | Recursos `.tres` em texto | `data/` | Regras | não |
| Partida | Estrada, carroça, personagens, câmera, efeitos | Cenas da Godot | `game/` | Regras, Dados, Rede | não |
| Rede | Criar e entrar em sala, transportar mensagens, avisar queda | Multiplayer da Godot, netfox, ENet, EOSG | `net/` | EOS | identificador do aparelho, IP |
| Interface | Menu, rotas, sala, HUD, entrega, oficina, cenas, opções | `Control`, textos em `ui/texts.csv` | `ui/` | Rede, Regras, Progresso | não |
| Progresso e opções | Ler e gravar arquivos locais, converter versão antiga | JSON e `ConfigFile` | `game/save/` | Regras | não |
| Suporte | Abrir o formulário no navegador, com jogo e versão | `OS.shell_open` | `ui/` | formulário externo | contato, só se a pessoa quiser |
| Arte e áudio | Originais e arquivos prontos | ver [ASSETS](ASSETS.md) | `art/`, `assets/` | | não |
| CI e exportação | Verificar e gerar os três builds | GitHub Actions | `.github/` | Godot | credenciais em secrets |

Não existem: servidor próprio, API, banco de dados, contas e tarefas agendadas.

### O que vem do Templo Torto
Copiado, sem biblioteca comum: `game/controls.gd`, `game/save/`, `game/pixel_view.gd`, `net/session.gd`, `net/eos.gd`, `ui/ui_kit.gd`, tela de opções, `tests/run.sh` e `tests/export.sh`. Conferir na cópia o que era só do templo.

## 3. Diagrama

```mermaid
flowchart LR
  UI[ui/ menu, sala, HUD, oficina] --> G[game/ partida]
  UI --> N[net/ sala e transporte]
  UI -->|abre no navegador| F[Formulário de suporte]
  G --> C[core/ regras puras]
  G --> D[(data/ rotas, cargas e preços)]
  G --> N
  G --> S[(user:// progresso e opções)]
  N -->|teste local| E[ENet]
  N -->|online| O[EOS]
```

Regra de dependência: `core/` não conhece ninguém. Só `net/` conhece ENet e EOS.

## 4. Fluxos principais

### Sozinho (US-05)
A mesma viagem roda com um anfitrião local e nenhum convidado. Nada de `net/eos.gd` é carregado, então falta de internet, de cadastro ou do addon não impede jogar.

### Rota (US-15 e US-18)
1. A rota é montada como cena na Godot.
2. Um script exporta para `data/` a altura do chão, o tipo de piso, os barrancos, os marcos e os desafios.
3. `core/` usa só esse arquivo. Rota nova é arquivo novo; só desafio novo pede código.
4. O CI refaz a exportação e falha se cena e dados não combinam.

### Tiro (US-01 a US-03)
1. Quem mira pede o tiro. O clarão e o som aparecem na hora, só no computador dessa pessoa.
2. Quem hospeda confere posto, carga do canhão e tempo, e calcula empurrão, giro e tranco em `core/`.
3. Se o tranco passa do limite da carga, `core/` decide qual volume cai e onde.
4. Todos recebem o novo estado da carroça e a lista de volumes.

### Online: quem decide o quê (US-06)

| Dado | Quem calcula | O que trafega |
|---|---|---|
| Direção da mira | Quem está no posto; os demais veem estimativa | Ângulo, 20 vezes por segundo |
| Tiro, carregamento, cinta, freio, conserto | Quem hospeda | Pedido e resultado |
| Carroça e tranco | Quem hospeda, com `core/` | Estado, 20 vezes por segundo |
| Volumes: na carroça, no chão, na mão, perdido | Quem hospeda, em ordem de chegada | Mensagem confiável |
| Andar no chão | Cada um prevê o seu; quem hospeda corrige | Comandos e posição |
| Desafios, dinheiro, compras | Quem hospeda, com `core/` | Mensagem confiável |
| Poeira, fumaça, balanço visual, som | Cada computador | Nada |

Todo volume tem número e está em um só lugar por vez. Pessoas na carroça têm posição relativa a ela, então o atraso não as faz escorregar. Motivos no [ADR 0002](adr/0002-carroca-e-carga.md).

### Suporte (US-21)
1. O botão "Fale com a gente" fica no menu e na pausa.
2. Ele abre o formulário no navegador. O endereço leva só o nome do jogo e a versão.
3. O formulário pede tipo (ajuda, erro ou ideia) e mensagem. Contato é opcional, com caixa de consentimento.
4. Se o navegador não abrir, a tela mostra o endereço para copiar.

**Ferramenta: [Tally](https://tally.so).** Vale para os seis jogos, com um formulário só. Conferido em 2026-12-25 nas páginas da empresa:

| Critério | Tally, plano grátis | Google Forms |
|---|---|---|
| Quem responde precisa de conta | Não; resposta enviada sem login em 2026-12-26 | Relatos de pedido de login; anexo exige conta Google |
| Limite de respostas | Sem limite no [uso normal](https://tally.so/help/fair-use-policy) (referência: 50 mil por mês) | não conferido |
| Jogo e versão pelo endereço | [Campo oculto, grátis](https://tally.so/help/hidden-fields) | não conferido |
| Exportar e apagar | [Sim, à mão](https://tally.so/help/gdpr); apagar sozinho por prazo só no plano pago | não conferido |
| Onde ficam os dados | Europa, criptografados | não conferido |

**Endereço:** `https://tally.so/r/OQ0x98?game=impossible-freight&version=<versão>`. Os campos ocultos são `game` (sempre `impossible-freight`) e `version` (a versão do jogo, por exemplo `0.1.0`).

O formulário está na conta do Lucas. O endereço fica em um único lugar do código, para trocar de ferramenta sem mexer no resto.

## 5. Dados

| Dado | Onde | Observação |
|---|---|---|
| Partida em andamento | Memória de quem hospeda | Some ao fim |
| Progresso | `user://empresa.json` | Número de versão; rotas, melhor entrega por rota e dificuldade, dinheiro, compras e enfeites |
| Opções | `user://options.cfg` | Valor inválido volta ao padrão |
| Salas | EOS | Somem quando esvaziam |
| Mensagens de suporte | Ferramenta do formulário | Fora do jogo |

- **Gravação segura:** arquivo temporário, cópia `.bak`, troca. Se o principal não abrir, usa a cópia.
- **Versão:** mudança de formato leva função de conversão e teste com arquivo antigo.

## 6. Segurança e privacidade
- **Autenticação:** sem cadastro. A EOS usa um identificador anônimo do aparelho, só no modo online.
- **Mensagem da rede não é confiável:** quem hospeda valida remetente, tipo, tamanho e limites. Nenhum objeto da Godot é lido da rede.
- **Segredos:** nomes em `.env.example`, valores fora do git. O que vai dentro do jogo pode ser extraído, então a política do cliente na EOS recebe só o necessário para salas. Este jogo tem cadastro próprio na Epic, feito pelo Lucas.
- **LGPD, no suporte:** contato opcional, usado só para responder; aviso de privacidade no formulário; apagar a pedido e, à mão, depois de 12 meses. Não pedir idade, documento, nome completo nem anexo.
- **LGPD, no online:** a página do jogo informa que o IP e o identificador do aparelho passam pela Epic e que, em conexão direta, participantes da sala podem descobrir o IP uns dos outros.
- **Addons:** versão fixa e leitura antes de instalar.

## 7. Ambientes e deploy
- **Ambientes:** local com ENet, teste com EOS, lançamento. Não há servidor web nem porta local fixa.
- **Distribuição:** grátis por enquanto; a loja é definida na issue `loja`. Voltar atrás é publicar de novo a versão anterior.
- **Mac e Windows:** sem assinatura paga, o sistema avisa ao abrir. As instruções ficam na página.

## 8. Qualidade e operação
- **Testes:** [TESTING.md](TESTING.md).
- **Diagnóstico:** log local, sem envio automático, sem código de sala nem IP.
- **Metas:** 60 quadros por segundo no Mac M4 Pro e no Nitro; jogável com 100 ms de atraso; build de até 300 MB.

## 9. Riscos

| Risco | Impacto | Resposta |
|---|---|---|
| Andar a tiro cansar em poucos minutos | A ideia central cai | Primeira pergunta do playtest, sem carga e sem arte |
| Um posto ficar sem o que fazer | Uma pessoa assiste às outras | Terceira pergunta do playtest; juntar segurar e consertar |
| Sozinho virar malabarismo | Metade da promessa cai | Ajudante desde a primeira viagem; medir no protótipo |
| Volume duplicado ou perdido, com atraso | Pagamento errado e briga | Um lugar por volume, decidido por quem hospeda; teste a 100 ms |
| Todas as cargas pedirem o mesmo jeito de atirar | Oito rotas iguais | `cargas_test.gd` compara o melhor jeito de cada uma |
| Parecer jogo de guerra | Contraria a marca | Saco de areia, som de rolha, revisão da loja |
| Retratar mal o Egito | Ofende e envelhece mal | Regra do GDD e revisão de texto e arte antes do lançamento |
| Oito cargas, três desafios e história no primeiro dia | Prazo longo | Três rotas completas antes das outras cinco |
| Serviço da Epic mudar ou cair | Online para | Solo não depende dele; `net/` isolado |

## 10. Decisões (ADR)

| ADR | Decisão | Status |
|---|---|---|
| [0001](adr/0001-stack.md) | Godot 4.7.2 e as ferramentas do Templo Torto | aceita |
| [0002](adr/0002-carroca-e-carga.md) | Carroça e carga em conta própria, decididas por quem hospeda | aceita |
